# Research: sources/gcc/zlib/gzread.c

## Purpose
This file implements gzip-file reading, including transparent pass-through for non-gzip input, buffered decompression, ungetc support, line reads, and read-side close handling.

## Important APIs/Data Structures
- Internal helpers `gz_load`, `gz_avail`, `gz_look`, `gz_decomp`, `gz_fetch`, `gz_skip`, and `gz_read` form the read pipeline.
- Public APIs include `gzread`, `gzfread`, `gzgetc`, `gzgetc_`, `gzungetc`, `gzgets`, `gzdirect`, and `gzclose_r`.
- The logic uses `gz_state.how` to switch among `LOOK`, `COPY`, and `GZIP` modes and stores pending output in `state->out` / `state->x`.

## Control Flow
`gz_look()` lazily allocates buffers, initializes inflate for gzip decoding, and peeks at the first bytes to decide whether to decompress or transparently copy. `gz_fetch()` then fills the output buffer either by direct file reads or by driving `inflate()` through `gz_decomp()`. `gz_read()` first satisfies any pending logical seek via `gz_skip()`, then repeatedly copies from buffered output, refills small requests through `gz_fetch()`, or for large requests reads/decompresses directly into the caller buffer. Higher-level entry points layer typed return conventions, single-character pushback, line reads, and final cleanup on top of that core.

## Dependencies
- `gzguts.h` and therefore the full internal `gz_state` contract.
- Public inflate APIs from zlib are used indirectly through the embedded `z_stream`.
- Low-level `read()` and `close()` are used for descriptor I/O and teardown.

## Integration Points
This is the read-half implementation for the public `gz*` API. It depends on `gzlib.c` for constructor state, error creation, and logical seek bookkeeping, and on `inflate.c` for actual gzip member decoding.

## Risks
- Transparent mode and gzip mode share one interface, so edge cases around partially written gzip headers or trailing garbage require careful state transitions.
- `gzungetc()` intentionally supports only bounded pushback into the internal output buffer; repeated pushback beyond capacity becomes a data error.
- The API must preserve legacy return conventions, so zero-length returns can mean either EOF or error depending on `state->err`.

## Test/Build Signals
- The file exposes both classic `gzread` and stdio-like adapters (`gzfread`, `gzgets`, `gzgetc`), which indicates library-compatibility coverage.
- Build correctness depends on inflate support being enabled and on the shared `gzguts.h` mode constants matching this implementation.
