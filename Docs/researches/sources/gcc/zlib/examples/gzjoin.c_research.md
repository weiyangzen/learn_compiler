# Research: sources/gcc/zlib/examples/gzjoin.c

## Purpose
`gzjoin.c` concatenates multiple gzip files into a single gzip file that decompresses to the concatenation of their uncompressed payloads, without recompressing the data and without recalculating the combined CRC from raw output bytes.

## Important APIs/Data Structures
- Error helper `bail()`.
- Buffered input type `bin` with operations `bopen()`, `bclose()`, `bload()`, `bget`, `bget4()`, `bskip()`.
- Gzip helpers: `gzhead()`, `put4()`, `zpull()`, `gzinit()`, `gzcopy()`.
- Uses `z_stream` with `inflateInit2(..., -15)` and `inflate(..., Z_BLOCK)`.
- Combines checksums with `crc32_combine()`.

## Control Flow
- `main()` writes a minimal output gzip header using `gzinit()`, then calls `gzcopy()` for each input file, passing `clr = true` for all but the final file.
- `gzcopy()`:
  - opens one gzip file and skips its header;
  - inflates the raw deflate stream with `Z_BLOCK`, tracking block boundaries and copying the used compressed bytes to output;
  - if `clr` is true, clears the last-block bit on the source's final block so the next member can be attached as continuation data;
  - pads to a byte boundary by appending empty blocks when needed;
  - combines the existing output CRC with the current member trailer CRC using `crc32_combine()`;
  - writes the final trailer only when processing the last gzip input.

## Dependencies
- Public zlib APIs: `inflateInit2()`, `inflate()`, `inflateEnd()`, `crc32()`, `crc32_combine()`.
- Standard/POSIX I/O: `fwrite`, `putc`, `open`, `read`, `lseek`, `close`, `malloc`, `free`.

## Integration Points
- Relies on `inflate(..., Z_BLOCK)` to expose member block boundaries and remaining-bit positions.
- Uses `crc32_combine()` to avoid re-streaming uncompressed payload through checksum logic.
- Outputs a standard gzip file with a minimal header, independent of source member headers.

## Risks
- The input files are assumed to be complete and correct beyond basic header checks and successful decompression; there is no deep integrity validation before copying.
- Bit-level last-block clearing and byte-boundary padding are delicate. Errors here would produce concatenated output that may only fail on decompression.
- It does not preserve source gzip metadata such as names or timestamps.

## Test/Build Signals
- Strong coverage for `crc32_combine()` and `Z_BLOCK` behavior.
- A useful regression target for gzip-member joining semantics, especially after changes to inflate block-boundary reporting.
