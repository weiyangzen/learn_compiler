# Research: sources/llvm-project/flang/lib/Semantics/resolve-names.h

## Purpose

`resolve-names.h` is the narrow public interface for Flang semantic name resolution in this subset. It declares entry points that bind parse-tree `parser::Name` nodes to semantic `Symbol`s, populate scopes, perform delayed specification-part resolution for symbols that need it, and expose a symbol dump hook.

The file is intentionally declaration-only. The implementation lives outside this work item, so this report treats the declarations as contracts consumed by the other listed files, especially `semantics.cpp` and `rewrite-parse-tree.cpp`.

## Important APIs/Data Structures

- `bool ResolveNames(SemanticsContext &, const parser::Program &, Scope &top)`: main name-resolution pass. It receives the shared `SemanticsContext`, the parsed program, and the top/global scope to populate.
- `void ResolveSpecificationParts(SemanticsContext &, const Symbol &)`: targeted resolver for a symbol's specification parts, likely used when module/procedure interfaces need delayed semantic completion.
- `void DumpSymbols(llvm::raw_ostream &)`: global symbol dump hook exposed for diagnostics/debugging.
- Forward declarations keep the header lightweight: `llvm::raw_ostream`, `parser::Program`, `Scope`, `SemanticsContext`, and `Symbol`.

## Control Flow

This header does not implement control flow. Its declared pass entry point is invoked in `semantics.cpp` as an early statement-semantics step before parse-tree rewrites, offset computation, declaration checking, expression checking, and statement-specific checkers.

The call order visible in this subset is:

1. `Semantics::Perform()` canonicalizes labels, DO constructs, OpenACC/OpenMP/CUDA constructs.
2. `PerformStatementSemantics()` calls `ResolveNames(context, program, context.globalScope())`.
3. Later passes assume names have `symbol` fields where possible; `rewrite-parse-tree.cpp` explicitly diagnoses unresolved names after fatal-error-free resolution.

## Dependencies

The header depends only on declarations from LLVM stream output, parser program representation, and Flang semantics classes. It avoids including heavy parser or semantics definitions.

## Integration Points

- `semantics.cpp` includes this header and treats `ResolveNames()` as the gateway from parsed/canonicalized syntax into a populated semantic scope tree.
- `rewrite-parse-tree.cpp` relies on resolved symbols to decide whether ambiguous statement-function syntax is actually an array assignment or pointer-valued function assignment, whether a `PRINT`/`READ`/`WRITE` name is a namelist, and whether names remain unresolved.
- `scope.cpp`, `symbol.cpp`, and `tools.cpp` provide the data model and helper predicates that name resolution populates and later consumers inspect.

## Risks

- The contract is brittle because later passes expect `parser::Name::symbol` to be present unless a fatal error already occurred. If `ResolveNames()` tolerates unresolved names without marking fatal errors, `RewriteParseTree()` reports internal errors.
- Since the header exposes only coarse pass entry points, call sites must preserve pass ordering. Running rewrite or expression analysis before `ResolveNames()` would produce invalid symbol-dependent decisions.
- `ResolveSpecificationParts()` takes a `Symbol` rather than a scope or parse node, so callers must ensure the symbol has enough associated semantic context to locate the relevant specification part.

## Test/Build Signals

- Build signal: any signature drift here should break `semantics.cpp` and other pass callers at compile time.
- Semantic test signal: name-resolution failures will usually surface as unresolved-name diagnostics in `rewrite-parse-tree.cpp`, failed declaration/expression checks in `semantics.cpp`, or changed output from symbol dump tooling.
- Focused regression areas include ambiguous statement functions, namelist I/O, host/use association, module/submodule symbols, and delayed specification-part resolution.
