# Research: sources/gcc/zlib/example.c

## Purpose
`example.c` is a self-contained functional demonstration of the zlib API. It acts as a broad smoke test for one-shot compression, streaming deflate/inflate, gzip file I/O, flush recovery, and preset dictionaries.

## Important APIs/Data Structures
- Utility macro `CHECK_ERR(err, msg)` terminates on any unexpected zlib status.
- Test routines:
  - `test_compress()` / `test_inflate()` for `compress()` and `uncompress()`.
  - `test_gzio()` for `gzopen()`, `gzputc()`, `gzputs()`, `gzprintf()`, `gzread()`, `gzseek()`, `gztell()`, `gzgetc()`, `gzungetc()`, `gzgets()`.
  - `test_deflate()` / `test_large_deflate()` for streaming compression with tiny and large buffers.
  - `test_large_inflate()` for streaming decompression volume checks.
  - `test_flush()` / `test_sync()` for `Z_FULL_FLUSH` and `inflateSync()`.
  - `test_dict_deflate()` / `test_dict_inflate()` for preset dictionary workflows.
- Shared fixtures: `hello`, `dictionary`, and global `dictId`.
- Uses `z_stream` directly for streaming cases.

## Control Flow
- `main()` verifies runtime vs compile-time zlib version compatibility, allocates cleared `compr` and `uncompr` buffers, then executes all test helpers in sequence.
- `test_compress()` performs one-shot compression and decompression around the `hello` string and checks round-trip correctness.
- `test_gzio()` writes a gzip file through the `gz*` API, then reopens it and verifies readback, seeking, ungetc, and line-oriented reads.
- `test_deflate()` and `test_inflate()` deliberately force `avail_in = avail_out = 1` to stress streaming logic with minimal buffers.
- `test_large_deflate()` changes compression parameters mid-stream using `deflateParams()`, mixing compressible zeros and already-compressed data to exercise mode transitions.
- `test_flush()` introduces a controlled corruption after `Z_FULL_FLUSH`; `test_sync()` then uses `inflateSync()` to recover past the damaged block and finish with the expected Adler mismatch.
- Dictionary tests compress with `deflateSetDictionary()`, capture the required Adler-32, and then feed that dictionary back during `inflate()` when `Z_NEED_DICT` is returned.

## Dependencies
- Public zlib interface via `zlib.h`.
- Standard C headers: `stdio.h`, and on `STDC` builds `string.h` and `stdlib.h`.
- Filesystem access for `test_gzio()` writing `foo.gz` or platform-specific `foo-gz`.

## Integration Points
- Exercises the canonical zlib API that external applications use.
- Serves as practical coverage for deeper implementation features in `deflate.c` and the inflate side of zlib.
- Demonstrates contracts that advanced examples depend on: stream state reuse, parameter switching, flush markers, dictionary checks, and gzip convenience APIs.

## Risks
- It is sample/test code, so it exits on first failure and is not designed for partial diagnostics or robust automation.
- Several tests assume specific behavioral contracts, such as `deflate()` reaching `Z_STREAM_END` immediately in some finish paths and `inflateSync()` recovering after a full-flush boundary.
- `test_large_deflate()` intentionally feeds compressed bytes back into a compressor; this is valid as an API stress case but not representative application behavior.

## Test/Build Signals
- The entire file is itself a test/build signal: successful execution indicates broad zlib API health.
- It covers small-buffer streaming, large-buffer streaming, gzip convenience I/O, sync-flush recovery, and preset dictionaries, making it a high-value regression sentinel for compressor/decompressor changes.
