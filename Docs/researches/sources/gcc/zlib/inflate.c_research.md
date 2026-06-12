# Research: sources/gcc/zlib/inflate.c

## Purpose
This is zlib's main decompression engine. It implements stream initialization, reset, header parsing, block decoding, dictionary support, window maintenance, synchronization/recovery helpers, and several advanced introspection APIs on top of the core inflate state machine.

## Important APIs/Data Structures
- Lifecycle APIs: `inflateInit_`, `inflateInit2_`, `inflateResetKeep`, `inflateReset`, `inflateReset2`, and `inflateEnd`.
- Core processing API: `inflate(z_streamp strm, int flush)`.
- Advanced APIs: `inflatePrime`, `inflateGetDictionary`, `inflateSetDictionary`, `inflateGetHeader`, `inflateSync`, `inflateSyncPoint`, `inflateCopy`, `inflateUndermine`, `inflateValidate`, `inflateMark`, and `inflateCodesUsed`.
- Internal helpers `inflateStateCheck()`, `fixedtables()`, `updatewindow()`, and optionally `makefixed()` support setup and maintenance.
- `struct inflate_state` from `inflate.h` stores all persistent header, block, window, code-table, and bit-buffer state.

## Control Flow
`inflate()` begins by validating the stream, loading local register copies, and then advancing through a large switch-based state machine. Header states parse raw, zlib, or gzip wrappers; `TYPE` and friends identify stored, fixed, or dynamic blocks; `TABLE/LENLENS/CODELENS` build dynamic Huffman tables; `LEN/LENEXT/DIST/DISTEXT/MATCH/LIT` decode payload bytes; and `CHECK/LENGTH/DONE` verify trailers. When enough input and output are available, the `LEN` state delegates to `inflate_fast()`. On each exit through `inf_leave`, the function restores stream pointers, updates totals and checksums, lazily allocates or refreshes the sliding window with `updatewindow()`, and returns `Z_OK`, `Z_BUF_ERROR`, `Z_STREAM_END`, or a fatal status depending on progress and state.

## Dependencies
- Internal headers `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`.
- Optionally includes generated `inffixed.h` or builds fixed tables at runtime under `BUILDFIXED`.
- Uses checksum helpers like `adler32()` and `crc32()` plus allocation hooks through the zlib stream object.
- Compile-time feature flags such as `GUNZIP`, `MAKEFIXED`, `INFLATE_STRICT`, and `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR` materially change behavior.

## Integration Points
This file is the central decompression implementation consumed directly by public zlib callers and indirectly by `gzread.c`, `gznorm.c`, `zpipe.c`, and `zran.c`. It shares Huffman table construction with `inftrees.c`, fast decoding with `inffast.c`, and an alternate callback front-end with `infback.c`.

## Risks
- The state machine is large and highly optimized, so behavioral changes can create subtle regressions in wrapper parsing, dictionary validation, or match-copy semantics.
- Error recovery helpers like `inflateSync()` intentionally mutate header-validation behavior, which is useful but easy to misuse.
- Window allocation is deferred for performance, meaning edge cases around partial output and dictionary injection depend on `updatewindow()` being called at the correct times.

## Test/Build Signals
- The change-history block and optional `MAKEFIXED` generator code are explicit maintenance signals.
- Successful builds require internal consistency with `inftrees`, `inffast`, and `inflate.h` constants such as `ENOUGH` and mode enums.
- The exposed advanced APIs imply broad downstream coverage even though no tests are embedded in this file.
