# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/gzfht_test.c

## Purpose
Implements the NX-GZIP fixed-Huffman compression test tool, producing NX gzip output for later decompression validation.

## Important APIs/Data Structures
Defines helpers `gzip_header_blank()`, `append_sync_flush()`, `set_bfinal()`, `compress_file()`, and `main()`, along with constants for file names/extensions and sysfs maximum request size.

## Control Flow
The program reads an input file, writes a gzip header, chunks input according to NX request limits, submits compression jobs, appends flush/final-block markers and trailer data, then writes the generated `.nx.gz` stream.

## Dependencies
Uses file/mmap/ioctl/endian/signal APIs, `utils.h`, `nxu.h`, `nx.h`, and shared VAS job submission from `gzip_vas.c`.

## Integration Points
Built as `gzfht_test` and used by `nx-gzip-test.sh` as the compression half of the NX-GZIP round trip.

## Risks
Correct gzip framing is as important as hardware completion. Off-by-one errors in final-block bits, sync flush, or request chunking can create streams that fail decompression despite successful NX jobs.

## Test/Build Signals
Pass/build signal is successful compression binary creation; runtime signal is a valid compressed stream that `gunz_test` can decompress to original data.
