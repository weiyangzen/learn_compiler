# Research: sources/llvm-project/flang/lib/Semantics/rewrite-parse-tree.cpp

## Purpose

`rewrite-parse-tree.cpp` performs semantic rewrites of the parser tree after name resolution. It fixes constructs that are syntactically ambiguous until symbols and types are known, and it strips non-SIMD OpenMP constructs for `-fopenmp-simd`.

The pass is deliberately mutating: it walks `parser::Program`, changes statement alternatives in place, moves misparsed statement functions into executable blocks as assignments, rewrites namelist I/O forms, and removes directive constructs that should not survive SIMD-only mode.

## Important APIs/Data Structures

- `bool RewriteParseTree(SemanticsContext &, parser::Program &)`: public entry point. It constructs `RewriteMutator`, walks the program, and returns whether fatal errors are absent.
- `RewriteMutator`: parser-tree visitor with `Pre`/`Post` hooks for program units, blocks, OpenMP constructs, I/O statements, action statements, names, and OpenACC object lists.
- `FixMisparsedStmtFuncs(parser::SpecificationPart &, parser::Block &)`: detects statement-function statements that resolved to object entities or data-pointer-valued functions, converts them to assignment statements, inserts them at the start of the execution block, and erases the declaration construct.
- `OpenMPSimdOnly(parser::Block &, bool)` and `OpenMPSimdOnly(parser::SpecificationPart &)`: remove or inline OpenMP constructs that are not valid/useful in SIMD-only mode.
- `ReturnsDataPointer(const Symbol &)`: follows function results and generic specifics to identify data-pointer-valued functions.
- `FixMisparsedUntaggedNamelistName()`: template helper for `READ`/`WRITE` namelist rewrites.

Key data structures include `parser::SpecificationPart`, `parser::Block`, `parser::ExecutionPartConstruct`, OpenMP parse-tree alternatives, `Symbol`, `GenericDetails`, `NamelistDetails`, and `ObjectEntityDetails`.

## Control Flow

The top-level flow is:

1. `RewriteParseTree()` creates `RewriteMutator`.
2. `parser::Walk()` dispatches visitor hooks throughout the parse tree.
3. `Post(parser::Name)` validates that names have symbols when there was no earlier fatal error.
4. Program-unit/block `Pre` hooks run statement-function repair and SIMD-only filtering before child traversal.
5. Several `Post` hooks repeat SIMD-only filtering after nested transformations so newly exposed blocks are also cleaned.
6. I/O statement hooks rewrite character `READ(CVAR)` and untagged namelist forms once symbol/type information is available.
7. `Post(parser::AccObjectList)` removes same-kind duplicate OpenACC objects already recorded by directive resolution.

Specific rewrites:

- `PRINT NML` with no output items and a namelist symbol becomes `WRITE(*, NML=NML)` after issuing a nonstandard-feature warning.
- `READ(CVAR)` where `CVAR` is character and otherwise parsed as unit becomes a format expression with no unit.
- `READ(unit, NMLNAME)` or `WRITE(unit, NMLNAME)` where the format expression names a namelist moves the name into `IoControlSpec` and clears the format.
- Non-SIMD OpenMP block/sections/atomic/critical constructs are erased or spliced into their containing block, while SIMD loops are preserved.

## Dependencies

- Parser infrastructure: `parse-tree.h`, `parse-tree-visitor.h`, parser tools, and OpenMP parser utilities.
- Semantic model: `SemanticsContext`, `Scope`, `Symbol`, `GenericDetails`, `NamelistDetails`, and semantic helper functions from `tools.h`.
- OpenMP directive sets from `flang/Semantics/openmp-directive-sets.h` and LLVM OpenMP directive IDs.
- `common::Indirection` and STL lists for parse-tree ownership and mutation.

## Integration Points

- Called from `PerformStatementSemantics()` in `semantics.cpp` immediately after `ResolveNames()` and before offset computation, declaration checking, and expression analysis.
- Consumes symbol/type information populated by name resolution and helpers in `tools.cpp`.
- Produces a normalized parse tree for later checkers, lowering-facing typed expression analysis, and directive canonicalization.
- Coordinates with directive resolution through `SemanticsContext::IsAccObjectDuplicate()`, deleting duplicates after they are diagnosed/recorded elsewhere.

## Risks

- In-place list splicing and erasure can invalidate iterators if future edits do not preserve the current careful `it` update pattern.
- The unresolved-name check intentionally reports an internal error only when no fatal error has already happened; changing fatal-error behavior in earlier passes can change diagnostics here.
- SIMD-only filtering is broad and structural. Incorrectly classifying OpenMP constructs may remove user code or preserve unsupported directive semantics.
- Statement-function repair depends on correct symbol classification. A symbol that is still generic, unresolved, or wrongly typed can cause a misparsed statement function to remain in the specification part.
- I/O rewrites mutate parse-tree variants with moved `parser::Name` or expression nodes, so added consumers must not assume the original parse shape remains.

## Test/Build Signals

- Build signal: parser variant layout changes or OpenMP directive enum changes should break this file at compile time.
- Runtime test signals include `flang` semantic tests for statement function ambiguity, array assignment in specification-like syntax, data-pointer-valued function assignments, namelist `PRINT`/`READ`/`WRITE`, character format reads, OpenACC duplicate object lists, and `-fopenmp-simd`.
- Diagnostic signal: unexpected `"Internal: no symbol found"` messages indicate name-resolution/pass-order regressions.
