# Research: sources/llvm-project/clang/test/Index/index-attrs.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-attrs.c`
C attribute-indexing coverage for Windows import/export attributes spelled both as `__declspec(...)` and GNU `__attribute__((...))`. Symbols are `export_function`, `export_gnu_attribute`, `import_function`, and `import_gnu_attribute`; config is `-target armv7-windows-gnu -fdeclspec`. Integration checks that indexed declarations carry `attribute(dllexport)` / `attribute(dllimport)` uniformly across spelling variants.
