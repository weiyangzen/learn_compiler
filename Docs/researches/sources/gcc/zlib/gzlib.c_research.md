# Research: sources/gcc/zlib/gzlib.c

## Purpose
This file implements the `gz*` operations shared by both readers and writers: opening streams, buffer configuration, logical seeking, position queries, EOF/error reporting, and shared error construction.

## Important APIs/Data Structures
- `gz_open()` is the internal constructor behind `gzopen`, `gzopen64`, `gzdopen`, and optionally `gzopen_w`.
- `gz_reset()` reinitializes a `gz_state` for a fresh read or write session.
- Public positioning/query APIs include `gzbuffer`, `gzrewind`, `gzseek64`, `gzseek`, `gztell64`, `gztell`, `gzoffset64`, `gzoffset`, `gzeof`, `gzerror`, and `gzclearerr`.
- `gz_error()` owns per-stream error strings and enforces the rule that fatal errors clear `x.have` so `gzgetc()` fails predictably.

## Control Flow
`gz_open()` parses the mode string, configures compression level and strategy flags, allocates `gz_state`, opens or adopts a file descriptor, records the starting offset for rewind, and leaves actual buffer allocation deferred until first use. `gzseek64()` normalizes `SEEK_SET` and `SEEK_CUR` requests into a pending skip, but takes a fast path for transparent raw-copy reads where it can seek the file descriptor directly. Query functions mainly validate mode and return cached counters, while `gz_error()` manages error-message lifecycle and path-prefixed diagnostics.

## Dependencies
- `gzguts.h` supplies the shared internal state and platform shims.
- System calls like `open`, `close`, and `lseek` or their large-file/Windows variants are used directly.
- Wide-character path support is conditional on Windows builds.

## Integration Points
This file is the common substrate for `gzread.c` and `gzwrite.c`. Read and write operations rely on the mode parsing, seek bookkeeping, and error machinery defined here, while `gzclose.c` relies on the mode field to choose the correct close path.

## Risks
- Mode parsing accepts many single-character modifiers, so unsupported or conflicting combinations can be ignored rather than rejected, which is user-friendly but permissive.
- Seeking in compressed streams is logical rather than physical; large backward seeks force a rewind and replay, which can surprise callers expecting true random access.
- Error messages allocate memory lazily and path formatting is platform dependent, so low-memory and portability paths need care.

## Test/Build Signals
- The code has explicit support for large-file APIs and Windows wide-character opens, which are strong build-configuration signals.
- No standalone tests live here; practical verification comes from `gz*` read/write callers successfully opening, seeking, rewinding, and querying state.
