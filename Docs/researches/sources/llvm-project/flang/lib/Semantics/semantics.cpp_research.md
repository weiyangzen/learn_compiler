# Research: sources/llvm-project/flang/lib/Semantics/semantics.cpp

## Purpose

`semantics.cpp` is the semantic pass orchestrator and main implementation file for `SemanticsContext` services in this subset. It wires parser canonicalization, label validation, name resolution, parse-tree rewriting, layout computation, declaration checks, expression checks, statement checks, directive checks, warnings, module-file writing, diagnostic emission, symbol dumping, common-block conflict tracking, and symbol use/definition tracking.

It is the central driver that determines pass order for Flang semantic analysis.

## Important APIs/Data Structures

- `bool Semantics::Perform()`: top-level semantic pipeline.
- `static bool PerformStatementSemantics(SemanticsContext &, parser::Program &)`: statement-level semantic pipeline after parser canonicalization.
- `SemanticsVisitor<C...>`: variadic parse-tree visitor that multiplexes checker `Enter`/`Leave` hooks, manages construct stack entries, and tracks statement source locations.
- `MiscChecker`: local checker for `ENTRY` placement and assigned-GOTO/ASSIGN variable requirements.
- `CommonBlockMap`: tracks common block appearances by object-file name, detects multiple initialization, warns about distinct named common sizes, and returns lowering-facing common block choices.
- `SemanticsContext` methods for default kind/type creation, fatal-error state, error-symbol tracking, source-to-scope lookup, active index variables, temp names, builtin modules, saved parse/program trees, common block mapping, and symbol used/defined sets.
- Dump helpers: `SemanticsContext::DumpSymbols()`, `Semantics::DumpSymbols()`, `DumpSymbolsSources()`, and `DoDumpSymbols()`.

Important checker aliases:

- `StatementSemanticsPass1 = ExprChecker`
- `StatementSemanticsPass2 = SemanticsVisitor<AllocateChecker, ArithmeticIfStmtChecker, AssignmentChecker, CaseChecker, CoarrayChecker, DataChecker, DeallocateChecker, DoForallChecker, IfStmtChecker, IoChecker, MiscChecker, NamelistChecker, NullifyChecker, PurityChecker, ReturnStmtChecker, SelectRankConstructChecker, SelectTypeChecker, StopChecker>`

## Control Flow

`Semantics::Perform()` runs:

1. Implicit builtin module loading, with special cases for building builtin/PPC intrinsic modules.
2. `ValidateLabels()`.
3. `parser::CanonicalizeDo()`.
4. `CanonicalizeAcc()`, `CanonicalizeOmp()`, and `CanonicalizeCUDA()`.
5. `PerformStatementSemantics()`.
6. `CanonicalizeDirectives()`.
7. `ModFileWriter(context).WriteAll()`.

`PerformStatementSemantics()` runs:

1. `ResolveNames()`.
2. `RewriteParseTree()`.
3. `ComputeOffsets()`.
4. `CheckDeclarations()`.
5. `ExprChecker` pass.
6. Statement checker visitor pass.
7. Optional OpenACC, OpenMP, and CUDA structure checkers based on enabled language features.
8. If no fatal parser messages exist, warnings for undefined function results, data initialization compilation into initializers, and warnings for unused/undefined locals.

`SemanticsVisitor` wraps all parse-tree walking with two important side effects: it pushes/pops construct nodes for checker context, and it updates `SemanticsContext::location` for statement nodes so diagnostics have accurate locations.

## Dependencies

- Almost every semantic checker in `lib/Semantics`, including declaration, data, I/O, purity, return, select, stop, OpenACC/OpenMP/CUDA, and allocation/deallocation checkers.
- Canonicalizers for DO, OpenACC, OpenMP, CUDA, and directives.
- Name resolution, parse-tree rewrite, label resolution, offset computation, and module-file writing.
- Parser visitor/tools, semantic expression support, scope/symbol/type model, default kind support, LLVM host target triple utilities, and LLVM raw streams.

## Integration Points

- Provides `SemanticsContext`, the shared mutable state object used across the listed files.
- Calls the public entry points from `resolve-names.h` and `rewrite-parse-tree.h`.
- Uses scope and symbol data from `scope.cpp` and `symbol.cpp` for dumping, scope indexing, common block handling, and diagnostics.
- Uses helper predicates from `tools.cpp` for initialization, common block naming, function result checks, and association handling.
- Module-file reader/writer interactions in `UseFortranBuiltinsModule()`, target-specific builtin loading, and final `WriteAll()` connect semantic state to module artifacts.

## Risks

- Pass order is critical. Moving `RewriteParseTree()` before `ResolveNames()` or `ComputeOffsets()` before parse-tree normalization would break symbol/type-dependent behavior.
- `SemanticsContext::SetError()` requires that a fatal diagnostic has already been emitted; otherwise it deliberately crashes. Callers must report before marking symbols erroneous.
- Scope-index lookup assumes `Scope::AddSourceRange()` maintained coherent ranges. Bad source ranges cause fatal `die()` calls.
- Builtin module loading depends on the front module name and target characteristics. Incorrect special-casing could recursively load a module while building it or miss PPC/CUDA builtins.
- `CommonBlockMap` merges by object name, including BIND(C) and underscoring policy; changes affect lowering-visible storage and diagnostics.
- Warnings for unused/undefined locals rely on `NoteDefinedSymbol()` and `NoteUsedSymbol()` calls from other passes being complete.

## Test/Build Signals

- Build signal: adding/removing checker APIs or semantic pass entry points will break this orchestrator.
- Pipeline tests should cover labels, canonicalized DO/directives, name resolution, declaration errors, expression semantics, each statement checker family, OpenACC/OpenMP/CUDA feature gating, module-file output, and builtin module special cases.
- Diagnostic tests should watch ordering and source locations because `EmitMessages()` resolves provenances and intermixes parser/semantic messages in source order.
- Symbol dump tests can catch changes in scope contents, common blocks, equivalence sets, and Cray pointer reporting.
