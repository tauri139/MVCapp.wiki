Loome uue projekti `File->New->Project` sealt valime `Templates->Visual C#->Web ja ASP.NET Core Web Application (.NET Core)`. Paneme nimeks DemoMVC;

Sealt võtame `Web Application`. Authentication peab olema `No Authentication` ja Host in the cloud ees EI TOHI olla linnukest. 

Võtame `Tools->NuGet Package Manager->Package Manager Console`.

kirjutame sinna: 
```
Install-Package Microsoft.EntityFrameworkCore.SqlServer
```
seejärel: 
```
Install-Package Microsoft.EntityFrameworkCore.Tools -Pre
```

```
Install-Package Microsoft.EntityFrameworkCore.Design
```

```
Install-Package Microsoft.EntityFrameworkCore.SqlServer.Design
```

Lähme project.json faili ja lisame viimase sõltuvuse seal (line 31). 
Otsime üles tools sektsiooni ja lisame sinna esimeseks:
```
"Microsoft.EntityFrameworkCore.Tools.DotNet": "1.0.0-preview3-final",
```

ja muudame: 
```
"Microsoft.Extensions.Logging": "1.1.1" versiooni peale.
```

ning 

```
"Microsoft.EntityFrameworkCore.Tools": "1.1.0-preview4-final", peale.
```

Teeme vastupidise mudeli andmebaasi abil. Selleks `Package Manager Console`'i: 
```
Scaffold-DbContext "Server=(localdb)\mssqllocaldb;Database=ActorDb; Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```

Kommenteerime välja osa ActorSbContext.cs failist:
```
        //protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        //{
        //    #warning To protect potentially sensitive information in your connection string, you should move it out of source code. See http://go.microsoft.com/fwlink/?LinkId=723263 for guidance on storing connection strings.
        //    optionsBuilder.UseSqlServer(@"Server=(localdb)\mssqllocaldb;Database=ActorDb; Trusted_Connection=True;");
        //}
```
Kopeerime väljakommenteeritud osast: 
```
@"Server=(localdb)\mssqllocaldb;Database=ActorDb; Trusted_Connection=True;"
```

Lisame konstruktori samasse faili:
```
        public ActorDbContext(DbContextOptions<ActorDbContext> options) : base(options)
        {

        }
```

Liigume edasi Startup.cs faili ja ConfigureServices juurde lisame:
```
var connection = @"Server=(localdb)\mssqllocaldb;Database=ActorDb; Trusted_Connection=True;";

services.AddDbContext<ActorDbContext>(options => options.UseSqlServer(connection));
```

sisetame nimeruumid ActorDbContext'ile ja UseSqlServer'ile (Ctrl + .).

Nüüd lisame uue kontrolleri, seda saab teha parem klikk Controllers kaustale ja `add->class`. Nimetame selle ActorsController'iks.

Lisame pärinevuse:
```
namespace DemoMVC.Controllers
{
    public class ActorsController : Controller
    {

    }
}
```
Ja Controller'ile külge ka nimeruum (Ctrl + .): `using Microsoft.AspNetCore.Mvc`.

Lisame konstruktori kirjutades lühendi ctor ja 2x tab.
Enne konstruktorit lisame: `private ActorDbContext _context;` ning nimeruum külge (Ctrl + .)

Näeb välja selline:
```
    public class ActorsController : Controller
    {
        private ActorDbContext _context;
        public ActorsController(ActorDbContext context)
        {
            _context = context;
        }
    }
```
Lisame index meetodi ActorsController klassi sisse:
```
        public IActionResult Index()
        {
            return View(_context.Actors.ToList());
        }
```
Ning seejärel ka Create meetodi ActorsController klassi sisse:
```
        public IActionResult Create()
        {
            return View();
        }
```
Loome ka teise Create meetodi, mis on mõeldud Post käskluse jaoks: 
```
        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Create(Actors actors)
        {
            //kui mudeli olek on kehtiv siis
            if (ModelState.IsValid)
            {
                //lisateks näitlejad
                _context.Actors.Add(actors);
                //salvestatakse
                _context.SaveChanges();
                //suunatakse tagasi Indexi lehele
                return RedirectToAction("Index");
            }
            //kui pole kehtiv, siis tagastame näitlejate vaate
            return View(actors);
        }
```
Loome nüüd vaated, selleks tuleb teha uus kaust Views kausta. Parem klikk Views kaustal ja `add->new folder`. Paneme nimeks Actors.

Seejärel loome Actors kausta uue vaate. Actors kaustal parem klikk `Add->New Item`, valime vaskult ASP.NET ja seejärel MVC View Page. Nime jätame samaks.

Kustutame faili tühjaks. Ning lisame:
```
@model IEnumerable<DemoMVC.Models.Actors>

@{ 
    ViewBag.Title = "Actors";
}

<h2>Actors</h2>

<p>
    <a asp-controller="Actors" asp-action="Create">Create New</a>
</p>

<table class="table">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Age</th>
        <th>AcademyWinner</th>
    </tr>

@foreach(var item in Model)
{
    <tr>
        <td>
            @Html.DisplayFor(modelItem=>item.Id)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.Name)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.Age)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.AcademyWinner)
        </td>
    </tr>
}
</table>
```

Seejärel loome Actors kausta uue vaate. Actors kaustal parem klikk Add->New Item, valime vaskult ASP.NET ja seejärel MVC View Page. Nimeks paneme Create.

Kustutame taaskord faili tühjaks ja lisame: 
```
@model DemoMVC.Models.Actors

@{ 
    ViewBag.Title = "New Actor";
}

<h2>@ViewData["Title"]</h2>

<form asp-controller="Actors" asp-action="Create" class="form-horizontal" role="form">
    <div class="form-horizontal">
        <div asp-validation-summary="All" class="text-danger"></div>

        <!-- Name -->
        <label asp-for="Name" class="col-md-2 control-label"></label>
        <div class="col-md-10">
            <input asp-for="Name" class="form-control"/>
            <span asp-validation-for="Name" class="text-danger"></span>
        </div>
        <!-- Age -->
        <label asp-for="Age" class="col-md-2 control-label"></label>
        <div class="col-md-10">
            <input asp-for="Age" class="form-control" />
            <span asp-validation-for="Age" class="text-danger"></span>
        </div>
        <!-- AcademyWinner -->
        <label asp-for="AcademyWinner" class="col-md-2 control-label"></label>
        <div class="col-md-10">
            <input asp-for="AcademyWinner" class="form-control" />
            <span asp-validation-for="AcademyWinner" class="text-danger"></span>
        </div>
        <!-- Create button -->
        <div class="form-group">
            <div class="col-md-offset-2 col-md-10">
                <input type="submit"  value="Create" class="btn btn-default" />
            </div>
        </div>
    </div>
</form>
```
Avame _Layout.cshtml faili ning lisame sinna ühe navigatsiooni elemendi juurde, et saaksime sealt kaudu näitlejatele ligi.
Lisame listi:
```
   <li><a asp-area="" asp-controller="Actors" asp-action="Index">Actors</a></li>
```