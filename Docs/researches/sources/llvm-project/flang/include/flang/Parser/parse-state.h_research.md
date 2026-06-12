# Research: sources/llvm-project/flang/include/flang/Parser/parse-state.h

## Purpose
Defines `Fortran::parser::ParseState`, the lightweight mutable state object passed through parser combinators. It tracks the current cooked-source cursor, parse limit, accumulated diagnostics, nested context, user state, source-form flags, recovery/conformance flags, deferred-message status, and token-match progress.

## Important APIs/Data Structures
- Constructor from `CookedSource` initializes the byte cursor and limit from the cooked source character block.
- Copy and move constructors/assignments intentionally preserve cheap backtracking state while moving `Messages` only for move operations.
- `messages()` and `context()` expose accumulated diagnostics and current context attachment.
- State flags include `anyErrorRecovery`, `anyConformanceViolation`, `inFixedForm`, `deferMessages`, `anyDeferredMessages`, and `anyTokenMatched`.
- `userState()`/`set_userState()` link parser state to external controls such as features and instrumentation.
- Cursor APIs include `GetLocation()`, `IsAtEnd()`, `UncheckedAdvance()`, `GetNextChar()`, `PeekAtNextChar()`, and `BytesRemaining()`.
- Diagnostic helpers include `PushContext()`, `PopContext()`, `Say()`, `Nonstandard()`, and `IsNonstandardOk()`.
- `CombineFailedParses()` merges two failed parse attempts and keeps the more informative or farther-reaching state.

## Control Flow
- Parsers copy `ParseState` for speculative parses, advance the cursor on matches, and either commit or combine failed alternatives.
- `Say()` emits at the current cursor or an explicit range unless `deferMessages` is set, in which case it only marks that deferred messages exist.
- `Nonstandard()` marks a conformance violation and emits a warning only when feature controls request it.
- `IsNonstandardOk()` checks whether a language feature is enabled before recording the nonstandard usage.
- `CombineFailedParses()` prefers states that kept messages, matched tokens, or reached farther into the input, and merges diagnostics when failures occur at the same position.

## Dependencies
- Depends on `CookedSource`, `CharBlock`, parser `Messages`, provenance types, `UserState`, and Flang language-feature controls.
- Uses Flang common idioms and standard optional/list/memory utilities.
- Assumes `CHECK` support through included common infrastructure for context stack correctness.

## Integration Points
- Every parser `Parse()` implementation receives and mutates this type.
- `instrumented-parser.h` uses `userState()`, current location, and message movement to log parser attempts.
- `message.h` provides the diagnostic storage and context attachment model used by `Say()` and context push/pop.
- Feature controls from `UserState` determine nonstandard-feature acceptance and warning behavior.

## Risks
- The class must remain cheap to copy; adding expensive fields can damage parser backtracking performance.
- The comment warns that any data-member changes must be reflected in all copy/move constructors and assignments.
- `UncheckedAdvance()` can move past the limit if callers use it incorrectly; safe consumers should check end state first or use guarded APIs.
- `CombineFailedParses()` encodes subtle diagnostic-priority rules, so small changes can alter user-facing parse errors.

## Test/Build Signals
- Build signals include parser combinators compiling with copy/move operations and all fields synchronized across constructors.
- Tests should cover cursor advancement, end-of-input behavior, message deferral, context stack attachment, nonstandard feature handling, failed-parse combination priorities, and token-match preference.
- Parser regression tests should confirm diagnostics remain stable across ambiguous grammar alternatives.
