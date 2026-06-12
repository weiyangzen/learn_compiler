# Research: sources/gcc/zlib/test/minigzip.c

## Purpose
`minigzip.c` is a compact gzip-like utility used as both an example program and an end-to-end zlib test harness. It demonstrates streaming compression and decompression over files or standard I/O and supports a small subset of `gzip`-style flags.

## Important APIs/Data Structures
The main public APIs are `gzopen`, `gzdopen`, `gzwrite`, `gzread`, `gzclose`, `gzerror`, and the various `Z_FILTERED`, `Z_HUFFMAN_ONLY`, and `Z_RLE` strategy selectors embedded in the mode string. Under `Z_SOLO`, the file defines its own local `gzFile_s` wrapper with a `FILE *`, error fields, and an embedded `z_stream`, plus simplified implementations of `gzopen`, `gzread`, `gzwrite`, `gzclose`, and `gzerror`.

## Control Flow
Startup parses the executable basename to infer `gunzip` or `zcat` behavior, then processes `-c`, `-d`, `-f`, `-h`, `-r`, and `-1` through `-9` options into an output mode string. If no files are provided, it wraps stdin/stdout with `gzdopen()` and streams data through `gz_compress()` or `gz_uncompress()`. With filenames, it either compresses each file to `file.gz` and deletes the original, decompresses from a `.gz`-suffixed or inferred input to the output file and deletes the compressed input, or writes results to stdout in copy-out mode. `USE_MMAP` adds a fast path that tries to map and compress an entire input file at once before falling back to buffered streaming.

## Dependencies
The program depends on `zlib.h`, the standard C runtime, and a large set of platform-specific compatibility headers or macros for DOS/OS2/Win32, VMS, RISC OS, Cygwin, and Windows CE. Optional behavior depends on `USE_MMAP`, `Z_SOLO`, `NO_snprintf`, and large-file/unistd availability.

## Integration Points
`minigzip` is built by many platform makefiles next to `example`, and those build scripts often use a shell pipeline through `minigzip` and `minigzip -d` as the simplest executable validation of zlib’s gzip I/O path. In `Z_SOLO` mode it also acts as a minimal self-hosted consumer of low-level deflate/inflate APIs without relying on the library’s gz* implementation.

## Risks
The file explicitly documents limited error checking and intentionally minimal filesystem behavior, so it is not production-grade gzip. The compile-time compatibility matrix is wide, making platform-specific regressions plausible. In `Z_SOLO` mode the local gz emulation only approximates the real gz subsystem, so test outcomes there do not prove complete feature parity.

## Test/Build Signals
A successful signal is lossless round-tripping of file or piped content, which many makefiles express as `echo hello world | minigzip | minigzip -d`. Additional evidence is correct handling of strategy and level options in the generated `outmode` string and clean file creation/removal behavior.
