# Research: sources/llvm-project/flang/lib/Parser/basic-parsers.h

## Purpose
This header defines Flang's fundamental parser-combinator library. The grammar files build typed recursive-descent parsers by composing these templates rather than hand-writing every parser state transition.

## Important APIs/data structures
- Parser protocol: a parser exposes `using resultType = ...` and `std::optional<resultType> Parse(ParseState &) const`.
- Primitive parsers include `fail`, `pure`, `ok`, and `nextCh`.
- State-control combinators include `attempt`, `lookAhead`, negation `operator!`, `withMessage`, `inContext`, `recovery`, and `localRecovery`.
- Composition combinators include `operator>>`, `operator/`, `first`, `operator||`, `many`, `some`, `skipMany`, `skipManyFast`, `maybe`, and `defaulted`.
- Construction and adaptation helpers include `applyFunction`, `applyLambda`, `applyMem`, `construct`, `indirect`, `nonemptySeparated`, and `sourced`.
- Feature-gating wrappers include `extension<LanguageFeature>` and `deprecated<LanguageFeature>`.

## Control flow
The combinators manipulate `ParseState` directly. Sequencing advances through two parsers and returns either the second or first result depending on the operator. Alternatives save a backtrack state, try each branch, and combine failed parses for diagnostics. Repetition parsers loop until failure or no forward progress. Optional/defaulted parsers backtrack on absence. Recovery preserves messages from a failed primary parse, tries a recovery parser with deferred messages, and marks error recovery when it succeeds.

## Dependencies
- Depends on `ParseState`, `Message`, `CharBlock`, `Provenance`, `UserState`, and Fortran language feature controls.
- Uses LLVM/common support through `flang/Common/idioms.h` and `flang/Common/indirection.h`.
- Uses standard library templates heavily: `optional`, `tuple`, `list`, `function`, type traits, and move semantics.

## Integration points
- Every listed grammar partition uses these combinators through `TYPE_PARSER` and `TYPE_CONTEXT_PARSER` definitions.
- `extension` and `deprecated` connect grammar acceptance to `UserState::features()` and strict conformance diagnostics.
- `sourced` populates parse-tree nodes with `CharBlock` source ranges, which later diagnostics and semantic checks rely on.
- `indirect` supports recursive parse-tree shapes without embedding large nodes directly.

## Risks
- Backtracking and message deferral are subtle; changing state restoration can produce cascaded diagnostics or missed parses.
- Alternatives are order-sensitive. Grammar files depend on longest or least-ambiguous alternatives being tried first.
- `many`/`some` must detect no-progress success to avoid infinite loops.
- Template changes can sharply affect compile time because this header is included by large grammar files.

## Test/build signals
- Parser regression tests should cover successful parsing, ambiguous alternatives, recovery diagnostics, feature-gated extensions, and source ranges.
- Build signal is important: this header is template-heavy and can cause compile-time or diagnostic explosions.
- Negative tests that assert specific error messages exercise `withMessage`, `recovery`, `MessageContextParser`, and expected-token merging.
