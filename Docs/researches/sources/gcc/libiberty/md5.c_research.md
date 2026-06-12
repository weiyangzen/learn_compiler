# Research: sources/gcc/libiberty/md5.c

## Purpose
Implements MD5 hashing for memory buffers and streams, following RFC 1321.

## Important APIs/Data Structures
Exports `md5_init_ctx`, `md5_read_ctx`, `md5_finish_ctx`, `md5_stream`, `md5_buffer`, `md5_process_bytes`, and `md5_process_block`. The central state structure is `struct md5_ctx`, which stores the chaining words, total byte count, buffered partial block, and buffered length.

## Control Flow
Callers initialize a context, feed bytes or whole blocks, then finalize to append MD5 padding and the length field before reading out the 16-byte digest. `md5_stream` layers file I/O on top of the same core block-processing routine.

## Dependencies
Depends on `md5.h`, `ansidecl.h`, `config.h`, and standard memory routines. Endianness handling is abstracted through the `SWAP` macro.

## Integration Points
This is a reusable digest implementation for tools that need deterministic content hashing without pulling in an external crypto library.

## Risks
MD5 is cryptographically broken for adversarial integrity use, so this is only safe for legacy compatibility, fingerprints, or non-security-sensitive deduplication. The block code is performance- and alignment-sensitive.

## Test/Build Signals
There is no local self-test harness in this file. Confidence should come from known-answer digest tests for buffers and streams on both little- and big-endian builds.
