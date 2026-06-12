# Research: sources/llvm-project/flang/lib/Parser/debug-parser.cpp

## Purpose
This file implements `DebugParser::Parse`, which emits an annotated parser-debug message at the current parse location when debug output is enabled.

## Important APIs/data structures
- `DebugParser::Parse(ParseState &)` returns `Success` unconditionally.
- `ParseState::userState()`, `ParseState::GetLocation()`, and `ParseState::context()` provide debug context.
- `UserState::debugOutput()` supplies the optional output stream.
- `Message` formats and emits the trace line using `UserState::allCooked()`.

## Control flow
`Parse()` checks whether a `UserState` exists and whether it has a debug output stream. If so, it copies the stored literal text into a `std::string`, constructs a message at the current parser location with the text `parser debug: %s`, attaches the current parser context, and emits it with cooked-source information. It then returns `Success` whether or not anything was emitted.

## Dependencies
- Includes `debug-parser.h`.
- Depends on `flang/Parser/user-state.h` for debug output and cooked-source access.
- Uses parser `Message` infrastructure transitively through included headers.

## Integration points
- Useful inside grammar definitions implemented in the listed parser files to trace parser reachability and context.
- Uses the same diagnostic emission machinery as real parser messages, so debug output includes source and context formatting.

## Risks
- Because it emits immediately, debug output does not follow normal speculative-message deferral semantics.
- Trace messages can be noisy in heavily backtracking grammar regions.
- Always succeeding means it must not be used as a guard or validation parser.

## Test/build signals
- Manual runs with parser debug output enabled should show `parser debug: ...` messages at expected locations.
- Normal parser tests should be unaffected unless temporary debug literals are accidentally committed into grammar code.
