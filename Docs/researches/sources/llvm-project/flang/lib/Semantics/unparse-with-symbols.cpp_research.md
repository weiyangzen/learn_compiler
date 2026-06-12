# Research: sources/llvm-project/flang/lib/Semantics/unparse-with-symbols.cpp

## Purpose
Adds symbol-definition and symbol-reference annotations to parser unparse output and can prepend parsed module files for used modules. It supports semantic regression tests that compare source text with explicit `!DEF` and `!REF` comments.

## Important APIs/Data Structures
The main API is `UnparseWithSymbols`; `UnparseWithModules` extends it by collecting `UseStmt` modules and emitting their `.mod` source text. `SymbolDumpVisitor` records symbol definitions by source position and prints reference comments after `parser::Name` nodes. `UsedModuleVisitor` finds used module symbols.

## Control Flow
The visitor walks the parse tree with parser traversal hooks, records symbol definitions before unparsing, and uses a callback from `parser::Unparse` to inject `!REF` comments as names are emitted. Module unparsing scans use statements first, then calls `GetModuleFile` for module source before the annotated program.

## Dependencies
Depends on parser parse-tree visitor/unparse APIs, semantic symbols and context, `mod-file.h`, LLVM raw streams, and ordered containers keyed by source positions. It assumes names have already been resolved to symbols by semantic analysis.

## Integration Points
Used by frontend debug option `-fdebug-unparse-with-symbols` and by `test/Semantics/test_symbols.py`. It also supports diagnostics and module-source inspection when tests need to correlate parsed names with symbol identities.

## Risks
The output is formatting-sensitive: source position ordering, comment insertion, module ordering, or details of host/use association can cause brittle test diffs. Missing symbol links in parse nodes result in silently absent annotations.

## Test/Build Signals
Build signal is successful compilation into semantics support. Test signal is symbol annotation tests run through the semantics test harness and any frontend invocation that compares `!DEF`/`!REF` output.
