# Research: sources/llvm-project/flang/include/flang/Semantics/unparse-with-symbols.h

## Purpose
Declares debugging/inspection unparsers that emit Fortran parse trees annotated with semantic symbol information or module information.

## Important APIs/Data Structures
`UnparseWithSymbols` writes a `parser::Program` with symbol annotations using a `common::LangOptions` instance and parser encoding. `UnparseWithModules` writes a program with module context through `SemanticsContext`.

## Control Flow
No implementation appears here. Callers provide an output stream, program tree, language/options context, and optional encoding; implementation performs traversal and rendering.

## Dependencies
Depends on parser character encoding declarations, forward-declared `parser::Program`, `SemanticsContext`, `common::LangOptions`, and `llvm::raw_ostream`.

## Integration Points
Used by Flang tools or debug modes that need to inspect semantic resolution, symbol attachment, and module information after semantic analysis.

## Risks
Output accuracy depends on parse tree nodes retaining symbol links and the unparser matching parser structures. Encoding defaults to UTF-8 but callers can override it.

## Test/Build Signals
Build signals come from debug/unparse tooling. Useful tests would compare symbol-annotated unparse output for resolved names, use associations, modules, and encoding-sensitive source.
