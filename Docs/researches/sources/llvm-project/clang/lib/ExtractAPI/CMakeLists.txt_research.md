# Research: sources/llvm-project/clang/lib/ExtractAPI/CMakeLists.txt

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/CMakeLists.txt`
Builds `clangExtractAPI` from the API model, ignores-list loader, consumer/action wiring, declaration-fragment builder, serializer, and typedef resolver. It links LLVM `Support` and `TargetParser`, plus Clang `AST`, `Basic`, `Frontend`, `InstallAPI`, `Lex`, and `UnifiedSymbolResolution`; that combination reflects a frontend-driven extraction pipeline that ends in symbol-graph JSON. Study note: serialization lives inside the same library, so extraction and output format evolution are tightly coupled here.
