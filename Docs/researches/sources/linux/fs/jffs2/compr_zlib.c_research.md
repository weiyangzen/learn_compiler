# Research: sources/linux/fs/jffs2/compr_zlib.c

## Purpose
Provides the zlib compressor backend for JFFS2, including workspace allocation and zlib stream setup.

## Important APIs/data structures
- `jffs2_zlib_compress()` deflates input into a bounded output buffer.
- `jffs2_zlib_decompress()` inflates compressed node data into the requested output length.
- Static `z_stream` objects `def_strm` and `inf_strm` hold shared zlib state.
- `deflate_mutex` and `inflate_mutex` serialize access to the shared streams.
- `jffs2_zlib_comp` registers the backend as `JFFS2_COMPR_ZLIB`.

## Control flow
Initialization allocates deflate and inflate workspaces, then registers the compressor. Compression initializes deflate at level 3, repeatedly feeds input while reserving `STREAM_END_SPACE`, finishes the stream, rejects output that is not smaller than input, and updates source/destination lengths. Decompression optionally skips zlib header/adler handling for ordinary deflate streams, initializes inflate with the computed window bits, runs until stream end or non-OK, then ends the stream.

## Dependencies
- Uses kernel zlib and zutil headers, vmalloc workspaces, mutexes, and JFFS2 node/list definitions.
- Depends on `compr.h` for compressor registration.
- Build is controlled by `CONFIG_JFFS2_ZLIB` through the header stubs.

## Integration points
- Usually one of the primary compression choices because its priority is higher than rtime/Rubin and lower than LZO.
- Force-zlib and mount compression override paths dispatch directly to this backend.
- Decompression is required for any on-flash node marked `JFFS2_COMPR_ZLIB`.

## Risks
- Compression and decompression streams are global, so mutex coverage is required for correctness.
- `jffs2_zlib_decompress()` logs unexpected inflate return values but returns 0 after `zlib_inflateEnd()`, relying on outer CRC checks to catch bad output.
- The `STREAM_END_SPACE` reserve is a fixed constant and tightly coupled to zlib finish behavior.

## Test/build signals
- Requires `CONFIG_JFFS2_ZLIB` and kernel zlib symbols.
- Force-zlib mount/write/read round trips and GC rewrites are high-value tests.
- Debug logs from deflate/inflate and warnings from the generic decompressor dispatcher are useful runtime signals.
