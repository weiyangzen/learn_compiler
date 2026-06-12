# Research: sources/linux/lib/zlib_inflate/inflate.h

## Purpose
`inflate.h` defines the private state machine modes and persistent state for the kernel zlib inflater.

## Important APIs/Data Structures
- `inflate_mode` enumerates all parser/decode/checksum modes, from `HEAD` through block decoding modes to `DONE`, `BAD`, `MEM`, and `SYNC`.
- `struct inflate_state` stores wrapper flags, checksum, sliding window metadata, bit accumulator, match copy fields, decode table pointers, dynamic table construction buffers, and the `codes[ENOUGH]` decode table arena.
- `REVERSE(q)` swaps byte order for 32-bit trailer/check fields.

## Control Flow
The header documents the intended state transitions. Runtime flow is implemented by `inflate.c`, which switches over `state->mode` and resumes at the saved mode across calls.

## Dependencies
It includes `inftrees.h` for `code`, `ENOUGH`, and dynamic table construction types.

## Integration Points
`inflate.c`, `inffast.c`, DFLTCC inflate code, and workspace definitions in `infutil.h` all depend on this layout. Hardware acceleration uses `GET_DFLTCC_STATE(state)` immediately after this structure in the workspace.

## Risks
Changing field order or size affects workspace layout and DFLTCC extension placement. Adding modes or altering transition semantics requires auditing every switch fallthrough in `inflate.c` and fast-path return mode in `inffast.c`.

## Test/Build Signals
Compilation catches many layout-dependent type errors. Functional signals are resumability tests that pause in each mode with limited input/output and then continue correctly.
