# Research: sources/llvm-project/flang/lib/Semantics/rewrite-parse-tree.h

## Purpose

`rewrite-parse-tree.h` exposes the semantic parse-tree rewrite pass. It is the public declaration used by the semantic driver to run post-name-resolution tree normalization.

The header keeps the interface minimal: one function, forward declarations for context and program types, and no implementation dependencies.

## Important APIs/Data Structures

- `bool RewriteParseTree(SemanticsContext &, parser::Program &)`: mutates a parsed program in place and returns whether semantic fatal errors are absent after the walk.
- Forward declarations: `parser::Program`, `parser::Messages`, and `SemanticsContext`.

`parser::Messages` is forward-declared but not used directly in the visible signature; it is likely retained because the implementation reports diagnostics through `SemanticsContext::messages()`.

## Control Flow

The header defines no control flow. In this subset, `semantics.cpp` calls `RewriteParseTree()` after `ResolveNames()` and before `ComputeOffsets()` and semantic checkers.

That placement is essential because the rewrite pass requires symbols from name resolution but must normalize ambiguous parse forms before expression and statement checkers consume them.

## Dependencies

The header has no includes beyond its guard. It relies on namespace-level forward declarations and therefore avoids pulling parser or semantics definitions into every caller.

## Integration Points

- Included by `semantics.cpp` for pass orchestration.
- Implemented by `rewrite-parse-tree.cpp`, where parser-tree visitor hooks perform statement-function, namelist I/O, character read, OpenMP SIMD-only, and OpenACC duplicate-object rewrites.
- The mutable `parser::Program &` signature signals to downstream passes that parse-tree alternatives may differ from the parser's initial output.

## Risks

- Callers must run name resolution before this pass. The API does not encode that precondition, but the implementation relies on `parser::Name::symbol`.
- The return value only reports fatal-error state; callers wanting detailed rewrite diagnostics must inspect `SemanticsContext`.
- Since the program is mutated in place, retaining references into affected parse-tree lists across this call would be unsafe.

## Test/Build Signals

- Build signal: signature changes affect `semantics.cpp` directly.
- Semantic signal: tests that inspect unparsed or symbol-annotated parse trees should reveal missed or incorrect rewrites.
- Pass-order signal: unresolved-symbol internal diagnostics from `rewrite-parse-tree.cpp` usually indicate this API was called before name resolution completed or after a fatal-error state was mishandled.
