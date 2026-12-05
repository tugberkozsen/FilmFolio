# FilmFolio

A movie library web app built with ASP.NET Core MVC, made as our B.Sc. graduation project at Atılım University (2023). Team project (5 people); I worked on the web development and UI design, and on the project documentation and reports.

## Features

- Register / log in with ASP.NET Core Identity (email confirmation included)
- Two roles: **Admin** manages movies and genres, **User** can comment and rate
- Movie pages with poster, details, comments and an average rating computed from user ratings
- Favorites list for each user

## Tech

- ASP.NET Core 7 MVC + Razor Pages (Identity UI)
- Entity Framework Core 7, SQL Server, code-first migrations
- Repository pattern for data access (`IMovieRepository`, `IMovieGenreRepository`, `IFavoriteRepository`, `ICommentRepository`), registered through the built-in DI container
- Bootstrap 5, jQuery

## Running locally

You need the .NET 7 SDK and SQL Server (LocalDB that comes with Visual Studio is enough).

```
git clone https://github.com/tugberkozsen/FilmFolio.git
cd FilmFolio
dotnet ef database update
dotnet run
```

If you're not using LocalDB, change `ConnectionStrings:DefaultConnection` in `appsettings.json`. `dotnet ef` needs the EF tools (`dotnet tool install --global dotnet-ef`).
