# Research: sources/gcc/zlib/contrib/inflate86/inffast.S

## Purpose
This file is a standalone hand-tuned assembly implementation of zlib's `inflate_fast()` routine for 32-bit x86, with optional MMX acceleration and runtime MMX detection.

## Important APIs/Data Structures
- Exported symbols: `inflate_fast` and, when runtime detection is enabled, `inflate_fast_use_mmx`.
- Embedded error strings for invalid literal/length code, invalid distance code, and invalid distance-too-far conditions.
- Hard-coded offsets into `z_stream` and `inflate_state`.
- Local stack layout stores `lmask`, `dmask`, `lcode`, `dcode`, `end`, `last`, `len`, `buf`, `beg`, `in`, `write`, `wsize`, `window`, `out`.
- Compile-time modes: `USE_MMX`, `NO_MMX`, or runtime-switching `RUN_TIME_MMX`.

## Control Flow
The routine sets up a custom stack frame, optionally probes CPU features to choose MMX or non-MMX paths, and then runs a tight decode loop over literal/length and distance codes using preloaded masks and table pointers. It includes fast copy cases for repeated distances, wrapped window sources, and end-of-block detection, while writing explicit error messages and `BAD` mode values into the stream state when malformed codes are encountered.

On exit it reconstructs canonical zlib state: computes the remaining bit count, restores `hold`, updates `next_in`/`next_out`, and recalculates `avail_in` and `avail_out` based on the buffered lookahead assumptions (`11` input bytes and `257` output bytes on the 32-bit path). The ELF tail annotates symbol type and size for linkers.

## Dependencies
- Requires GNU assembler syntax for either COFF or ELF object formats.
- Hard-coupled to 32-bit `z_stream` and `inflate_state` layouts from historical zlib internals.
- Uses MMX, `cpuid`, and x86 string operations depending on build mode.

## Integration Points
- Serves as a drop-in optimized replacement for `inflate_fast()` in selected zlib builds.
- Shares status/error side effects with the main inflate engine by writing `strm->msg` and `state->mode`.
- Closely parallels the wrapper-based `inffas86.c` implementation.

## Risks
- The file's own comments acknowledge strong version sensitivity to zlib internal offsets and limited platform testing.
- Runtime MMX heuristics are historically performance-sensitive and may age poorly on newer CPUs.
- Manual reconstruction of `avail_in`/`avail_out` from speculative buffer reads is subtle and easy to break with upstream changes.

## Test/Build Signals
- Successful assembly into the target object format is required.
- End-to-end inflate regression tests should validate both MMX and non-MMX paths where available.
- Error strings and mode updates provide observable signals for malformed-stream tests.
