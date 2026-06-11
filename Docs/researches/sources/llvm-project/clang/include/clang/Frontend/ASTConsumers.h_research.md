# Research: sources/llvm-project/clang/include/clang/Frontend/ASTConsumers.h

Source group: `group-004802-ff930e1cdc4a`
Grouped report: `Docs/researches/groups/group-004802-ff930e1cdc4a_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/ASTConsumers.h`
- Purpose: declares factory functions for common `ASTConsumer` implementations used by Clang frontend tools.
- Important symbols/configuration: `CreateASTPrinter`, `CreateASTDumper` (two overloads), `CreateASTDeclNodeLister`, and `CreateASTViewer`. The dumper interface is configurable via `FilterString`, `DumpDecls`, `Deserialize`, `DumpLookups`, `DumpDeclTypes`, and `ASTDumpOutputFormat`.
- Dependencies: relies on `clang/AST/ASTDumperUtils.h` for dump formatting enums and `clang/Basic/LLVM.h` for `StringRef`/`raw_ostream`.
- Integration role: this header is a frontend convenience layer. Tools can request a ready-made consumer without knowing the concrete implementation classes.
- Risks: ownership differs by overload: some APIs take `std::unique_ptr<raw_ostream>`, one takes a borrowed `raw_ostream &`. Filtering and dump-format behavior live elsewhere, so this header alone does not define exact output stability.
- Study notes: useful as a map of supported AST presentation modes. Implementation details and output guarantees must be studied in the corresponding `.cpp` files.
