# Research: sources/gcc/zlib/gzclose.c

## Purpose
This file provides the public `gzclose()` entry point while keeping close-path dispatch isolated from the larger read and write implementations. Its main value is link-time granularity: callers that use only `gzclose_r()` or `gzclose_w()` can avoid pulling in unneeded compression or decompression code.

## Important APIs/Data Structures
- `gzclose(gzFile file)` is the only symbol defined here.
- It downcasts `gzFile` to internal `gz_statep` from `gzguts.h` in order to inspect `state->mode`.
- It delegates to `gzclose_r()` or `gzclose_w()`, which are defined in the read/write compilation units.

## Control Flow
If `NO_GZCOMPRESS` is not defined, `gzclose()` validates the handle, examines whether the stream is in read mode, and dispatches to the appropriate close routine. If compression support is compiled out, it unconditionally uses `gzclose_r()`. There is no local cleanup logic beyond argument validation.

## Dependencies
- `gzguts.h` supplies the internal `gz_state` layout and prototypes for `gzclose_r()` and `gzclose_w()`.
- Conditional compilation depends on `NO_GZCOMPRESS` from the zlib build configuration.

## Integration Points
This is the public close symbol consumed by applications using the `gz*` API. It integrates the read path in `gzread.c` and the write path in `gzwrite.c` without duplicating either cleanup sequence.

## Risks
- The dispatch assumes the handle is a valid `gz_state`; corrupted or foreign `gzFile` objects cannot be defended against here.
- Link-time optimization could reduce the file-separation benefit, but the intent remains to keep closure logic modular.

## Test/Build Signals
- The file is tiny and intended to compile into the library unconditionally.
- Its comment explicitly states the link-selection rationale, which is the main build signal for this compilation unit.
