# Research: sources/llvm-project/clang/lib/Frontend/ASTConsumers.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Frontend/ASTConsumers.cpp`
Purpose: implements frontend `ASTConsumer` utilities for printing, dumping, listing, and viewing ASTs.

Important symbols/configuration:
- `ASTPrinter` combines `ASTConsumer` with `RecursiveASTVisitor`; modes are `DumpFull`, `Dump`, `Print`, `None`.
- Filter behavior is substring-based on qualified declaration names via `filterMatches()`.
- `DumpLookups` and `DumpDeclTypes` add lookup-table dumping or type dumping beyond normal decl print/dump behavior.
- `ASTDeclNodeLister` prints qualified names of all `NamedDecl`s.
- `ASTViewer` prints top-level function/ObjC method declarations and calls `viewAST()` on bodies.

Dependencies:
- Uses `ASTConsumer`, `ASTContext`, `RecursiveASTVisitor`, `PrettyPrinter`, `raw_ostream`, and AST dump/print facilities.

Integration role:
- These are utility consumers instantiated by frontend factory functions like `CreateASTPrinter`, `CreateASTDumper`, `CreateASTDeclNodeLister`, and `CreateASTViewer`.

Risks:
- Filtering is simple substring matching on qualified names, so output selection is coarse.
- `ASTViewer` is intentionally narrow: only functions and ObjC methods with bodies are visualized.

Study notes:
- `TraverseDecl` override in `ASTPrinter` is the key behavior: match, print once, then stop descending to avoid duplicate output.
- Factory functions show which combinations of flags map to which consumer modes.
