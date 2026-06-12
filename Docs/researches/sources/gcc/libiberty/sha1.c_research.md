# Research: sources/gcc/libiberty/sha1.c

## Purpose
This file implements SHA-1 hashing for memory buffers and streams, including optional x86 hardware-accelerated block processing. It provides the standard init/update/final/read pattern plus convenience helpers for hashing an entire buffer or `FILE *` stream.

## Important APIs and Data Structures
The central state type is `struct sha1_ctx` from `sha1.h`, holding:
- The five SHA-1 state words `A`..`E`
- A 64-bit byte count split across `total[2]`
- A buffered partial block and `buflen`

Primary exported functions:
- `sha1_init_ctx`
- `sha1_read_ctx`
- `sha1_finish_ctx`
- `sha1_stream`
- `sha1_buffer`
- `sha1_process_bytes`
- `sha1_process_block`

Key constants/macros:
- `BLOCKSIZE` for stream reads
- `fillbuf` for SHA-1 padding
- `SWAP` for endian conversion
- Round constants `K1`..`K4`
- Boolean round functions `F1`..`F4`

Optional accelerated path:
- `sha1_hw_process_bytes`
- `sha1_hw_process_block`
These are compiled only when `HAVE_X86_SHA1_HW_SUPPORT` is defined.

## Control Flow
Typical buffer hashing flow:
1. `sha1_init_ctx` seeds the initial SHA-1 constants.
2. `sha1_process_bytes` appends new data, flushing full 64-byte chunks through `sha1_process_block`.
3. `sha1_finish_ctx` appends padding and bit length, processes the final block(s), and writes the digest with `sha1_read_ctx`.

`sha1_stream` wraps that process around repeated `fread` calls:
- Read up to `BLOCKSIZE`.
- Process complete blocks immediately.
- Handle partial final data and EOF/error distinctions carefully.

`sha1_process_block` is the scalar compression core:
- Convert input words to host order.
- Expand the message schedule through the rotating `M(I)` macro.
- Execute the 80 SHA-1 rounds through the `R(...)` macro.
- Fold the working variables back into the context.

The hardware path mirrors the byte-buffering logic but swaps the compression routine for SHA instruction intrinsics.

## Dependencies
- Includes `config.h` and `sha1.h`.
- Uses `<string.h>` and optionally `unlocked-io.h`.
- Optional x86 acceleration depends on `<x86intrin.h>` and `<cpuid.h>`.
- Endianness and unaligned-access behavior are controlled by build macros such as `WORDS_BIGENDIAN` and `_STRING_ARCH_unaligned`.

## Integration Points
- Intended as a reusable utility within libiberty/GCC for hashing files or in-memory artifacts.
- The stream API integrates directly with stdio callers; the buffer API suits compiler caches, object processing, or digesting generated content.
- The optional x86 path lets the same external API benefit from CPU feature-aware builds.

## Risks
- SHA-1 is cryptographically obsolete for collision resistance; this code is suitable for legacy integrity or indexing use, not modern adversarial signature design.
- The file-level comment says digests are written in little-endian byte order from `sha1_read_ctx`, so callers must consume bytes, not host integers, to avoid portability mistakes.
- Stream hashing uses blocking `fread` semantics and only special-cases `EINTR` indirectly through stdio behavior.
- The accelerated path increases maintenance complexity because it duplicates the block-feeding logic.

## Test and Build Signals
- Compile-time guards select between scalar and x86 SHA-intrinsic implementations.
- Static assertions are not present, but there are alignment-aware fallbacks for unaligned inputs.
- The code is structured like classic GNU digest implementations, with separate init/update/final interfaces that are easy to validate against known SHA-1 vectors.
- `BLOCKSIZE % 64 != 0` triggers a build error, protecting a core invariant.
