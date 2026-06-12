# Research: sources/llvm-project/flang/include/flang/Semantics/dump-expr.h

## Purpose
Declares `DumpEvaluateExpr`, a developer/debugging utility that renders `evaluate::Expr` trees and related semantic/evaluate nodes in a readable indented form.

## Important APIs/Data Structures
- `DumpEvaluateExpr` owns an `llvm::raw_ostream &` and indentation level.
- Static template helpers `Dump(x)` and `Dump(stream, x)`.
- Type-name extraction helper `TypeOf<T>` uses compiler-specific pretty-function strings.
- Many overloaded/private `Show` functions handle symbols, descriptors of evaluate data references, procedure references, constants, constructors, operations, conditionals, vectors, variants, optionals, and indirections.
- `LLVM_DUMP_METHOD` helpers `DumpEvExpr` for common expression/reference types.

## Control Flow
The dumper recursively visits expression variants, indirections, containers, and typed evaluate nodes. It indents before composite nodes, prints leaf summaries, and outdents afterward. Type-specific `Show` overloads are defined elsewhere.

## Dependencies
Includes evaluate tools, semantic symbol definitions, LLVM string utilities, and standard memory/optional/string/variant/vector headers.

## Integration Points
Used in debugging, assertions, and developer dump workflows for semantic expression analysis. It bridges semantic symbols and evaluate expression trees for inspection.

## Risks
This is not a stable serialization format. Compiler-specific type-name extraction may return empty strings on unsupported compilers. Missing `Show` overloads for new evaluate node types can reduce dump usefulness or cause unexpected generic formatting.

## Test/Build Signals
Build signals are template instantiation success and availability of `LLVM_DUMP_METHOD` functions in debug builds. Tests or developer checks can dump representative expressions, data refs, substrings, function refs, constructors, and operations to confirm readable indentation.
