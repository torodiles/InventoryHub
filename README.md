# InventoryHub

A small full-stack inventory app built with **Blazor WebAssembly** and an **ASP.NET Core Minimal API** on .NET 9, as the final project of Microsoft's Full-Stack Integration course. The front end lists products with their price, stock, and category, fetched from the API.

The course was about building the app together with Microsoft Copilot. [SUMMARY.md](SUMMARY.md) is my reflection on where it helped and where I had to check its suggestions.

## What it does

- **ServerApp** (Minimal API) serves `GET /api/productlist`: products with a nested category object, cached in memory for five minutes with `IMemoryCache` so the list isn't rebuilt on every request.
- **ClientApp** (Blazor WebAssembly) fetches the list with `HttpClient` and shows it on the products page (`/fetchproducts`), with error handling for a server that is down or returns malformed JSON.
- CORS is set up so the client and server can run on different ports.

## Running it

You need the [.NET 9 SDK](https://dotnet.microsoft.com/download).

```bash
# Terminal 1: the API
cd ServerApp
dotnet run

# Terminal 2: the Blazor app
cd ClientApp
dotnet run
```

Open the address the ClientApp prints and add `/fetchproducts` to it. The client expects the API at `http://localhost:5133` (the ServerApp's default); if yours runs elsewhere, update the base address in `ClientApp/Program.cs`.

## Project structure

```
ServerApp/Program.cs               the Minimal API and its cache
ClientApp/Pages/FetchProducts.razor the products page
ClientApp/Program.cs               HttpClient base address
SUMMARY.md                         reflection on building it with Copilot
```
