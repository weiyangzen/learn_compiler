# Research: sources/linux/include/linux/decompress/unzstd.h

## Purpose
`unzstd.h` declares the Zstandard decompressor entry point used by kernel decompression paths.

## Important APIs/data structures
The only API is `unzstd()` with the standard decompressor parameters: input buffer and length, fill and flush callbacks, output buffer, input-position pointer, and error callback.

## Control flow
Generic code dispatches Zstandard streams to `unzstd()`, providing either complete input or streaming refill and either direct output storage or flushing callbacks.

## Dependencies
The header has no explicit includes and is suitable for constrained decompressor build environments.

## Integration points
`unzstd()` matches the `decompress_fn` convention from `generic.h`, allowing shared method detection and invocation.

## Risks
The caller must supply callbacks and buffers that match the selected mode. Zstandard workspace needs are handled by implementation code, so early boot memory configuration must be tested.

## Test/build signals
Build signal is Zstandard decompressor compilation. Runtime signals include successful decompression of known zstd payloads, error callback behavior for corrupt streams, and correct position accounting.
