# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/gunz_test.c

## Purpose
Implements the NX-GZIP decompression test tool for `.nx.gz`/gzip-style streams using the NX accelerator.

## Important APIs/Data Structures
Defines FIFO/ring-buffer macros, gzip parsing state, `decompress_file()`, and `main()`. It uses NX request structures from `nxu.h`, `nx.h`, and `crb.h`.

## Control Flow
`main` parses input/output arguments, opens files, initializes NX function state, and calls `decompress_file()`. The decompressor reads gzip input, builds NX CRB/CPB/DDE descriptors, submits jobs through VAS, manages history/output buffers, and writes decompressed data while checking checksums/status.

## Dependencies
Uses stdio/file/mmap/ioctl/endian/signal APIs plus NX headers and the shared `gzip_vas.c` implementation linked by the Makefile.

## Integration Points
Built as `gunz_test` and invoked by `nx-gzip-test.sh` after `gzfht_test` creates compressed data.

## Risks
Large streaming state and hardware status handling make partial-buffer, checksum, and retry paths risky. Device faults, page faults, and unsupported accelerator functions must be handled distinctly from data-format errors.

## Test/Build Signals
Runtime pass means NX decompression produced the expected output and hardware CSB completion status/checksums were acceptable.
