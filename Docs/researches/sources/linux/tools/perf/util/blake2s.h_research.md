# Research: sources/linux/tools/perf/util/blake2s.h

## Purpose
Defines the public BLAKE2s context, constants, initialization helpers, and streaming API declarations.

## Important APIs/Data Structures
`BLAKE2S_BLOCK_SIZE` is 64 bytes. `struct blake2s_ctx` stores chaining state `h`, byte counter `t`, finalization flags `f`, the block buffer, buffered length, and output length. `enum blake2s_iv` defines the eight BLAKE2s IV words. Inline APIs are `__blake2s_init()`, `blake2s_init()`, and `blake2s_init_key()`.

## Control Flow
Initialization seeds the hash state with IV constants and parameter block bits, clears counters and flags, and optionally preloads a padded key block by setting `buflen` to one full block.

## Dependencies
It depends on `<linux/types.h>` and `<string.h>`. The implementation expects callers to use the matching `.c` file for update and final.

## Integration Points
This header is the only interface needed by consumers of the BLAKE2s implementation. Keyed and unkeyed initialization share the same internal helper.

## Risks
The inline initializer does not validate `outlen <= 32` or `keylen <= 32`; misuse can produce invalid parameter blocks or buffer issues if a key exceeds the block size. Because initialization is inline, any contract fixes must preserve call-site behavior.

## Test/Build Signals
Build signal is successful inclusion from C files without requiring perf-specific headers. Runtime correctness is signaled by matching standard BLAKE2s test vectors for both keyed and unkeyed modes.
