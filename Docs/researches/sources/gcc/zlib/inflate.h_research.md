# Research: sources/gcc/zlib/inflate.h

## Purpose
This private header defines the persistent inflate state object and the mode enumeration that drives the decompression state machine.

## Important APIs/Data Structures
- `inflate_mode` enumerates every decompression phase, from wrapper parsing (`HEAD`, `FLAGS`, `TIME`, ...) through block decoding (`TYPE`, `TABLE`, `LEN`, `MATCH`, ...) to trailer validation and recovery states (`CHECK`, `DONE`, `BAD`, `SYNC`).
- `struct inflate_state` stores the back-pointer to `z_stream`, wrapper flags, checksum and header tracking, sliding-window metadata, bit accumulator, copy/match state, dynamic-table work arrays, final decode tables, and debug/introspection fields like `back` and `was`.
- The `GUNZIP` macro selection here controls whether gzip wrapper support is compiled into `inflate.c`.

## Control Flow
The header comment includes the authoritative state-transition sketch used by `inflate.c`. That diagram is more than documentation: it is the conceptual contract the implementation follows across repeated calls.

## Dependencies
- It assumes `zlib.h` and `inftrees.h` types such as `gz_headerp`, `z_streamp`, `code`, and `ENOUGH` are available before inclusion by implementation files.
- Optional gzip support is controlled through `NO_GZIP`/`GUNZIP` preprocessing.

## Integration Points
Both `inflate.c` and `infback.c` instantiate and mutate this structure. Other internal files like `inffast.c` inspect selected fields to perform optimized decoding.

## Risks
- This structure is large and tightly packed with invariants across many fields; changing one field's meaning can break multiple translation units.
- Because it is private and explicitly unstable, application code must not depend on it even if it is visible in the source tree.

## Test/Build Signals
- The warning comment explicitly forbids application use.
- The mode-transition comment is a strong maintenance signal for reviewers and anyone validating behavior in `inflate.c` or `infback.c`.
