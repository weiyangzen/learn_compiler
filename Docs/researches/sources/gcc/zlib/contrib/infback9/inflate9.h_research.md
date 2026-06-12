# Research: sources/gcc/zlib/contrib/infback9/inflate9.h

## Purpose
This header defines the reduced internal inflate state used by the deflate64 `inflateBack9` decoder.

## Important APIs/Data Structures
- `inflate_mode` enum with states `TYPE`, `STORED`, `TABLE`, `LEN`, `DONE`, `BAD`.
- `struct inflate_state` containing:
  - `window`
  - dynamic-table counters `ncode`, `nlen`, `ndist`, `have`
  - `next`
  - temporary arrays `lens[320]`, `work[288]`
  - decode table storage `codes[ENOUGH]`

## Control Flow
The comments encode the decoder's state machine: block-type dispatch from `TYPE`, stored-block handling through `STORED`, dynamic-table setup through the omitted substeps described in comments, code decoding in `LEN`, and terminal states `DONE` or `BAD`. The actual transitions are implemented in `infback9.c`.

## Dependencies
- Relies on `code` and `ENOUGH` from `inftree9.h`.
- Intended only for the `infback9` implementation.

## Integration Points
- Supplies the state allocation layout used by `inflateBack9Init_()` and mutated by `inflateBack9()`.
- Encapsulates just enough table-building and window state for the callback-style deflate64 decoder.

## Risks
- The header is explicitly internal and not stable for application use.
- The state layout must stay synchronized with the decode logic and table-size constants.
- The comments mention intermediate states not present in the enum, which is a reminder that this is a trimmed implementation-specific view rather than the full zlib inflate state machine.

## Test/Build Signals
- Successful compilation demonstrates consistency with `inftree9.h` constants and `infback9.c` field accesses.
- Runtime decode tests exercise whether the table arrays are large enough and state transitions are valid.
