# Research: sources/llvm-project/flang/lib/Semantics/resolve-directives.h

## Purpose

This header declares the public semantic entry points for resolving OpenACC and OpenMP directive-related names inside a parser program unit. It intentionally exposes only the two driver functions and forward declarations, keeping directive visitor implementation details private to `resolve-directives.cpp`.

## Important APIs/data structures

- `ResolveAccParts(SemanticsContext &, const parser::ProgramUnit &, Scope *topScope)` resolves OpenACC directive references in one program unit. The optional `topScope` lets routine constructs use an externally supplied top-level scope when needed.
- `ResolveOmpParts(SemanticsContext &, const parser::ProgramUnit &)` resolves OpenMP directive references in one program unit.
- Forward declarations cover `parser::Name`, `parser::Program`, `parser::ProgramUnit`, `Scope`, and `SemanticsContext`; only `ProgramUnit`, `Scope`, and `SemanticsContext` participate in the exported signatures.

## Control flow

The header itself has no runtime control flow. Its contract is that callers pass an already parsed program unit and semantic context to the appropriate resolver. The implementation decides whether the corresponding language feature is enabled, walks the parse tree, and mutates semantic symbols and parser name bindings.

## Dependencies

- The header depends only on forward declarations and namespace structure, so it avoids pulling parser and semantics implementation headers into clients.
- The implementation behind these declarations depends on parser tree traversal, directive parse nodes, semantic scopes, symbols, expression analysis, and OpenACC/OpenMP semantic utilities.

## Integration points

- Included by semantic orchestration code that wants directive resolution after ordinary scope/name setup.
- Provides the boundary between generic semantic analysis and directive-specific OpenACC/OpenMP symbol handling.
- `ResolveAccParts` integrates with scope creation through its `Scope *topScope` parameter; `ResolveOmpParts` derives its scopes from source locations and `SemanticsContext`.

## Risks

- The exported signatures assume a complete `parser::ProgramUnit` and valid `SemanticsContext`; calling too early in semantic analysis would leave names or scopes unresolved.
- `Scope *topScope` is nullable, so implementation and callers must agree on when routine constructs require a supplied scope.
- Keeping only broad entry points here makes directive behavior easy to invoke but hides side effects: callers must know these functions mutate parser name bindings and semantic symbols.

## Test/build signals

- Header build health is indicated by successful compilation of clients with only forward declarations, proving no unnecessary full parser or semantics type definitions leak through.
- Behavioral test signals belong to the implementation: OpenACC/OpenMP directive clauses should resolve and diagnose only when their language features are enabled.
- Include-guard coverage is `FORTRAN_SEMANTICS_RESOLVE_DIRECTIVES_H_`.
