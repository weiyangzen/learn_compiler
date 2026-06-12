# Research: sources/llvm-project/flang/include/flang/Parser/instrumented-parser.h

## Purpose
Provides optional parser instrumentation for Flang's parser combinators. It records parser attempts by source position and tag, supports replay-aware failure decisions, and preserves ordinary parser behavior when instrumentation is disabled.

## Important APIs/Data Structures
- `ParsingLog` stores per-position parser activity and exposes `clear()`, `Fails()`, `Note()`, and `Dump()`.
- `ParsingLog::LogForPosition::Entry` records pass/fail state, count, deferred-message status, and associated `Messages` for a specific `MessageFixedText` tag.
- `InstrumentedParser<PA>` wraps a parser object while preserving `PA::resultType`.
- `instrumented(tag, parser)` is the public helper that constructs an `InstrumentedParser`.

## Control Flow
- `InstrumentedParser::Parse()` checks `ParseState::userState()` and then `UserState::log()`.
- If no log is available, it directly calls the wrapped parser.
- With logging enabled, it captures the current source location, asks `ParsingLog::Fails()` whether this tagged parser should fail immediately, saves current messages, runs the wrapped parser, calls `Note()` with the result status, restores saved messages by annexing them back, and returns the parse result.
- `ParsingLog::Dump()` later emits the collected trace against `AllCookedSources`.

## Dependencies
- Depends on `parse-state.h` for parser cursor and message state, `user-state.h` for access to the optional log, and `message.h`/`provenance.h` for tags and source reporting.
- Uses `std::map` keyed by byte position and message tag, plus `std::optional` through the wrapped parser contract.
- Forward-declares `llvm::raw_ostream` for dump output.

## Integration Points
- Integrated by parser combinator construction sites that wrap selected parsers with `instrumented()`.
- Controlled through `UserState` and parser options that enable instrumented parsing.
- The log's `Messages` handling connects instrumentation to normal parse diagnostics without permanently stealing messages from the active `ParseState`.

## Risks
- Instrumentation changes performance characteristics because every wrapped parse can map by position and tag.
- Correctness relies on the wrapper restoring messages around the delegated parse; changes to message ownership or `ParseState` copy/move semantics could affect trace fidelity.
- `MessageFixedText` tags need to be stable and descriptive, or dumps become difficult to interpret.

## Test/Build Signals
- Build signals include template instantiation against representative parser combinators with valid `resultType` aliases.
- Tests should compare parse results with instrumentation on and off to ensure identical syntax behavior.
- Instrumentation-specific tests should cover repeated attempts at the same source position, immediate logged failures, deferred messages, and readable `Dump()` output.
