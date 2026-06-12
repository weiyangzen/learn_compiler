# Research: sources/llvm-project/flang/lib/Parser/instrumented-parser.cpp

## Purpose
This file implements `ParsingLog`, a parser logging/cache structure that records whether tagged parser attempts at specific input positions passed or failed, how often they were seen, and which diagnostics were associated with non-deferred attempts.

## Important APIs/data structures
- `ParsingLog::clear()` removes all per-position log entries.
- `operator<(const MessageFixedText &, const MessageFixedText &)` orders tags by message-text address for map keys.
- `ParsingLog::Fails(const char *at, const MessageFixedText &tag, ParseState &state)` answers whether a prior tagged parse at a location should fail fast and optionally copies saved messages.
- `ParsingLog::Note(const char *at, const MessageFixedText &tag, bool pass, const ParseState &state)` records the first or repeated result for a tagged parse at a location.
- `ParsingLog::Dump(llvm::raw_ostream &, const AllCookedSources &) const` emits the log as parser messages plus pass/fail counts and saved diagnostics.

## Control flow
The log indexes entries by reinterpreting the input character pointer as an integer offset, then by `MessageFixedText` tag. `Fails()` looks up a prior entry and declines fast failure when the prior result was recorded with deferred messages but the current parse needs real messages. Otherwise it increments the count, copies saved messages when appropriate, and returns whether the remembered result was a failure. `Note()` creates or updates the entry, preserving the first pass/fail result and copying messages once a non-deferred parse is available. `Dump()` walks positions and tags, emits the tag at the recorded source location, prints pass/fail count text, and emits saved messages.

## Dependencies
- Includes `flang/Parser/instrumented-parser.h` for `ParsingLog`.
- Includes `flang/Parser/message.h` and `flang/Parser/provenance.h` for diagnostic emission.
- Uses `llvm/Support/raw_ostream.h` and `<map>`.

## Integration points
- Parser wrappers using tags can consult `Fails()` before redoing known failed parses and call `Note()` after a parse attempt.
- Saved `Messages` preserve diagnostics for replay when a cached result is used.
- `Dump()` integrates with `AllCookedSources` so logs can be reported at source locations.

## Risks
- Pointer values are used as map keys, so the log is meaningful only for the lifetime and identity of the current cooked source buffer.
- Deferred-message handling is delicate; failing fast when messages are needed would suppress diagnostics.
- `Note()` asserts repeated observations for the same position/tag have the same pass/fail result.
- Tag ordering by text address is stable for process-local literals but is not lexicographic.

## Test/build signals
- Build verifies the implementation matches `ParsingLog` declarations.
- Tests should compare parse behavior with logging enabled and disabled, especially for failures with deferred and non-deferred messages.
- Dump-output tests can validate source locations, pass/fail counts, and replayed diagnostics for a small input.
