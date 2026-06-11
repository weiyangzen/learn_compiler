# Research: sources/llvm-project/clang/lib/AST/DeclPrinter.cpp

Source group: `group-004829-80c9a0577506`
Grouped report: `Docs/researches/groups/group-004829-80c9a0577506_research.md`

## `sources/llvm-project/clang/lib/AST/DeclPrinter.cpp`
- Purpose: pretty-printer for `Decl` AST nodes, reconstructing C/C++/ObjC/OpenMP/OpenACC/HLSL-like source from declarations.
- Important symbols: `DeclPrinter` visitor; `prettyPrintAttributes` and `prettyPrintPragmas`; `VisitDeclContext` grouping/terminator logic; `VisitFunctionDecl`; ObjC printers (`VisitObjC*`, `PrintObjCMethodType`, `PrintObjCTypeParams`); OpenMP/OpenACC visitors; template parameter/argument printers.
- Dependencies/configuration: depends on `PrintingPolicy`, `ASTContext`, many AST decl/expr/type classes, source-order attribute placement via `SourceManager`, `OMPClausePrinter`, and `OpenACCClausePrinter`.
- Integration role: shared rendering backend for diagnostics, dumps, tests, and API surfaces that need stable textual representations of declarations.
- Risks: output fidelity is policy-sensitive and intentionally lossy in places; many cases special-case implicit/invalid declarations, grouped tags, pragmas, and body/terminator suppression, so formatting regressions can be easy to introduce.
- Study notes: `VisitDeclContext` is the control center for statement grouping and newline/semicolon policy; ObjC/OpenMP/OpenACC printing paths are good cross-references for how those AST nodes are expected to serialize.
