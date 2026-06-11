# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsXCore.def

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsXCore.def`
A legacy macro-based builtin database for XCore, using the older `.def` style rather than TableGen. Each `BUILTIN` line encodes name, type string, and attribute string in the same format as `Builtins.def`, then undefines `BUILTIN` for includer hygiene. Integration is simple: includers define `BUILTIN` to materialize declarations or tables. Risk is readability and maintainability compared with newer `.td` files; the compact type/attribute encodings require external knowledge to interpret correctly.
