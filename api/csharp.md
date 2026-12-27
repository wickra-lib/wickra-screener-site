# C#

Idiomatic .NET over the C ABI. Construct a `Screener` from a JSON spec, then drive
it with `Command(json) -> json`.

```bash
dotnet add package Wickra.Screener
```

```csharp
using Wickra.Screener;

var spec = """
{"universe":["AAA","BBB"],
 "condition":{"type":"cmp",
   "left":{"kind":"price","field":"close"},
   "op":"gt","right":{"kind":"const","value":10.0}}}
""";

using var screener = new Screener(spec);
var response = screener.Command("""
{"cmd":"scan","data":{
  "AAA":[{"time":1,"open":5,"high":5,"low":5,"close":5,"volume":1}],
  "BBB":[{"time":1,"open":15,"high":15,"low":15,"close":15,"volume":1}]}}
""");
Console.WriteLine(response); // BBB matches
```

Targets .NET 8.

## More

- [NuGet](https://www.nuget.org/packages/Wickra.Screener)
- [Source & examples](https://github.com/wickra-lib/wickra-screener/tree/main/examples/csharp)
