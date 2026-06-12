# Research: sources/llvm-project/flang/include/flang/Parser/token-sequence.h

## Purpose

This header declares `TokenSequence`, a compact buffer for preprocessing tokens. It stores contiguous characters, token start offsets, open-token state, and per-character provenance mappings used by the preprocessor and prescanner.

## Important APIs/data structures

- `start_` stores closed token starts, `nextStart_` marks the start of the current open token, `char_` stores bytes, and `provenances_` maps bytes to original source ranges.
- Token accessors include `SizeInTokens`, `SizeInChars`, `TokenAt`, `CharAt`, `CurrentOpenToken`, `ToCharBlock`, and `ToString`.
- Mutation APIs include `PutNextTokenChar`, `CloseToken`, `ReopenLastToken`, `Put`, `CopyAll`, `AppendRange`, and `CopyWithProvenance`.
- Cleanup and normalization APIs include `ToLowerCase`, `RemoveBlanks`, `RemoveRedundantBlanks`, `ClipComment`, and parentheses or character validation helpers.
- Provenance APIs include character, token, interval, and whole-sequence range queries.

## Control flow

The prescanner builds tokens by appending characters with provenance and closing tokens. The preprocessor copies, slices, lowercases, strips blanks, checks syntax, and emits final token text into `CookedSource`. Token-level provenance survives these transformations through `OffsetToProvenanceMappings`.

## Dependencies

The header depends on `char-block.h`, `provenance.h`, `Messages`, `Prescanner`, and LLVM output streams for dumps. It uses standard vectors and strings for storage.

## Integration points

- `Preprocessor::MacroReplacement` consumes and produces `TokenSequence`.
- `Definition` stores replacement token sequences.
- `CookedSource` receives emitted token sequence text.
- Diagnostics for bad Fortran characters or parentheses use `Messages` and `Prescanner` context.

## Risks

- Open-token semantics are subtle: appending a range can merge into an open token or close before copying depending on API.
- Token indices and character offsets must remain synchronized after mutation.
- Removing blanks and clipping comments must preserve enough provenance for useful diagnostics.
- `GetMutableCharData` exposes internal storage and assumes non-empty data.

## Test/build signals

Tests should exercise token creation, copying ranges, open-token reopening, macro argument token boundaries, provenance after transformations, blank removal, comment clipping, bad-character checks, and bad parenthesis diagnostics.
