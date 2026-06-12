# Research: sources/gcc/zlib/minigzip.c

## Purpose
This is a small gzip-like utility built on zlib's `gz*` API. It demonstrates file and pipeline compression/decompression, a few compression-mode flags, and minimal filename handling.

## Important APIs/Data Structures
- `gz_compress()` and optional `gz_compress_mmap()` handle compression from `FILE *` to `gzFile`.
- `gz_uncompress()` handles decompression from `gzFile` to `FILE *`.
- `file_compress()` and `file_uncompress()` implement filename-based transforms and unlink the source file afterward.
- `main()` parses `-c`, `-d`, `-f`, `-h`, `-r`, and `-1`..`-9`, and also switches behavior based on invocation name (`gunzip`, `zcat`).

## Control Flow
The utility sets an output mode string like `wb6`, optionally appends a strategy letter, then either operates on standard streams or iterates over file arguments. Compression paths open or adopt a `gzFile` and stream input through `gzwrite()` or a whole-file `mmap()` shortcut; decompression paths stream through `gzread()`. Filename mode constructs or strips the gzip suffix and removes the original file on success.

## Dependencies
- `zlib.h` and standard C file/string/allocation headers.
- Optional `mmap` support depends on `USE_MMAP` and relevant system headers.
- There are extensive platform branches for DOS-family systems, VMS, RISC OS, Metrowerks, and Windows CE error formatting.

## Integration Points
This program sits on top of the public `gz*` API implemented in `gzlib.c`, `gzread.c`, and `gzwrite.c`. It is an example consumer of that higher-level API, contrasting with `zpipe.c`, which uses raw `inflate()` and `deflate()` directly.

## Risks
- The file comments explicitly warn that error handling and filesystem edge cases are intentionally limited.
- The tool unlinks originals after successful transformation, so integration into automated flows must treat it as destructive.
- Filename logic is intentionally simple and can be awkward on legacy systems or unusual suffix patterns.

## Test/Build Signals
- The program has a full `main()` and is commonly built as one of zlib's example utilities.
- Platform conditionals and optional `USE_MMAP` support make it a useful build-coverage target for the `gz*` API surface.
