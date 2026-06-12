# Research: sources/gcc/zlib/test/example.c

## Purpose
This sample program is zlib’s broad functional smoke test for core memory-buffer APIs, gzip file APIs, dictionary support, parameter retuning, sync recovery, and version checks. It is also an executable usage example showing idiomatic `z_stream` setup and basic error handling.

## Important APIs/Data Structures
The key data structure is `z_stream`, initialized repeatedly for compression and decompression scenarios. Important APIs exercised include `compress`, `uncompress`, `deflateInit`, `deflate`, `deflateEnd`, `inflateInit`, `inflate`, `inflateEnd`, `gzopen`, `gzputc`, `gzputs`, `gzprintf`, `gzread`, `gzseek`, `gztell`, `gzgetc`, `gzungetc`, `gzgets`, `deflateParams`, `inflateSync`, `deflateSetDictionary`, `inflateSetDictionary`, `zlibVersion`, and `zlibCompileFlags`.

## Control Flow
`main()` checks the linked zlib version against the compile-time version, allocates large zeroed work buffers, optionally runs gzip file tests when `Z_SOLO` is not defined, then runs a sequence of focused tests. These helpers cover direct buffer compression/decompression, tiny-buffer streaming deflate/inflate loops, large-buffer compression with dynamic compression-level changes, large-buffer inflate, full-flush plus recovery using `inflateSync`, and preset-dictionary round trips. Each helper validates output content or stream status and exits on first inconsistency via `CHECK_ERR` or explicit comparisons.

## Dependencies
The file depends on the public `zlib.h` API and standard C library facilities from `stdio.h`, `string.h`, `stdlib.h`, and platform-specific filename conventions via preprocessor checks. In non-`Z_SOLO` builds it also depends on the gzip I/O subsystem being enabled.

## Integration Points
This source is built by many platform makefiles and is the canonical executable used to verify that a zlib build links and behaves correctly. It integrates directly with `test/minigzip.c` at the build-system level and indirectly validates implementation files like `uncompr.c`, `trees.c`, and the inflate/deflate engines.

## Risks
As a sample test, it favors breadth over exhaustive assertions and uses process exit on failure, which is fine for smoke testing but not for fine-grained diagnostics. Some branches are compile-configuration-dependent (`Z_SOLO`, `NO_GZCOMPRESS`), so not every build exercises the same surface. It also depends on the filesystem for gzip tests, which can obscure pure library failures with I/O issues.

## Test/Build Signals
Expected signals are printed confirmations like `uncompress():`, `gzread():`, `inflate():`, `large_inflate(): OK`, `after inflateSync():`, and `inflate with dictionary:`. A clean exit from `example` is used by multiple makefiles as the primary build-validation signal.
