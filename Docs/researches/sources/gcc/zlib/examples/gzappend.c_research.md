# Research: sources/gcc/zlib/examples/gzappend.c

## Purpose
`gzappend.c` appends new compressed content to an existing gzip file in place, without rewriting the whole file. It scans the existing deflate stream to locate the final block, clears its last-block bit, seeds a new raw deflate stream with the prior dictionary and leftover bits, and writes a replacement trailer.

## Important APIs/Data Structures
- Utility functions: `bye()`, `gcd()`, `rotate()`.
- Buffered gzip reader type `file` with helpers `readin()`, `readmore()`, `read1`, `skip()`, `read4()`, `gzheader()`.
- Core operations:
  - `gzscan()` inspects and partially inflates the existing gzip file to recover append state.
  - `gztack()` compresses one input file or stdin and appends it to the target gzip stream.
- Uses raw deflate/inflate APIs: `inflateInit2(..., -15)`, `deflateInit2(..., -15, ...)`, `deflateSetDictionary()`, `deflatePrime()`.

## Control Flow
- `main()` optionally parses a `-0`..`-9` compression level, opens the target gzip via `gzscan()`, then appends named files or stdin through `gztack()`.
- `gzscan()`:
  - opens the gzip file read/write and parses its gzip header;
  - inflates the raw deflate payload with `Z_BLOCK`, preserving the last 32 KiB of uncompressed output and recording the location/bit offset of the final deflate block;
  - verifies the gzip trailer CRC and length;
  - clears the previous last-block bit in the file;
  - initializes a new raw deflate stream with the recovered dictionary, carried-over CRC/total count, and any leftover bits from the prior stream.
- `gztack()` reads append input, updates CRC, runs `deflate()` until completion, writes compressed bytes directly to the gzip file, and if this is the final append source, writes a fresh gzip trailer.

## Dependencies
- Public zlib APIs: `inflate()`, `inflateInit2()`, `deflate()`, `deflateInit2()`, `deflateSetDictionary()`, `deflatePrime()`, `crc32()`.
- POSIX file APIs: `open`, `read`, `write`, `lseek`, `close`.
- Standard C headers: `stdio.h`, `stdlib.h`, `string.h`.

## Integration Points
- Heavily depends on advanced compressor features from `deflate.c`, especially raw streams, dictionary priming, and pending-bit priming.
- Uses `inflate(..., Z_BLOCK)` to surface block boundaries and unused-bit information from the decompressor.
- Demonstrates gzip-stream surgery without recompressing prior data.

## Risks
- The file comments explicitly note that failure can corrupt the target gzip file because modification is in place.
- Correctness depends on exact block-boundary tracking and bit rewriting; a bug here can produce subtly invalid gzip files.
- The code assumes the target is writable and seekable and warns that trailing junk will be overwritten.
- Manual header/trailer parsing means malformed or uncommon gzip variants can fail hard.

## Test/Build Signals
- Good coverage for `Z_BLOCK`, raw deflate/inflate, `deflatePrime()`, and dictionary continuation semantics.
- Successful execution indicates that compressor and decompressor block-boundary metadata agree well enough to splice streams safely.
