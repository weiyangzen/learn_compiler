# Research: sources/llvm-project/flang/lib/Parser/debug-parser.h

## Purpose
This header declares a temporary grammar tracing parser, exposed through the `"_debug"` user-defined literal. It is intended for local parser debugging, not production grammar behavior.

## Important APIs/data structures
- `DebugParser` is a parser combinator with `using resultType = Success`.
- `DebugParser(const char *str, std::size_t n)` stores a message pointer and length.
- `std::optional<Success> Parse(ParseState &) const` is implemented in `debug-parser.cpp`.
- `operator""_debug(const char[], std::size_t)` creates a `DebugParser` from a string literal.

## Control flow
The header only defines construction and literal conversion. Any grammar expression can insert `"message"_debug`; at parse time it succeeds without consuming input and may emit trace output depending on `UserState`.

## Dependencies
- Includes `basic-parsers.h` for `Success`.
- Includes `flang/Parser/parse-state.h` for `ParseState`.
- Uses `<cstddef>` and `<optional>`.

## Integration points
- Can be composed with the same `>>`, `||`, and other combinators as normal parsers.
- Emits through `UserState::debugOutput()` in the implementation, so it is controlled by parser user-state configuration.

## Risks
- The file comment explicitly says it is for temporary modifications and should not be left in production grammar paths.
- The parser always succeeds, so accidental insertion can change only diagnostics/timing, but placement in alternatives may still affect trace volume and debugging interpretation.

## Test/build signals
- Build signal is successful compilation of the literal and class declaration.
- Manual parser-debug sessions are the intended validation path.
- Production tests should not depend on this parser being present in grammar definitions.
