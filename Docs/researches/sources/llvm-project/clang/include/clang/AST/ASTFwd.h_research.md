# Research: sources/llvm-project/clang/include/clang/AST/ASTFwd.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTFwd.h`
- Purpose: forward declarations for the AST node graph and related classes.
- Important symbols: forward-declared `Decl` subclasses via `DeclNodes.inc`, `Stmt` subclasses via `StmtNodes.inc`, `Type` subclasses via `TypeNodes.inc`, OpenMP clauses, attrs, and a few extra AST helper classes.
- Dependencies: generated `.inc` node lists and OpenMP/attribute lists.
- Integration role: reduces compile-time coupling for headers that only need pointers/references to AST entities.
- Risks: any code needing complete types must not rely on this header alone; generated include lists mean forward declarations track node inventory indirectly.
- Study notes: this file is a good map of AST class families and generated-node taxonomy.
