# Research: sources/gcc/zlib/contrib/minizip/minizip.c

## Purpose
- This file implements the `minizip` command-line demo for creating or appending ZIP archives through the MiniZip zip API.
- It serves both as a functional example of archive creation and as a lightweight utility for compressing files with optional password protection and Zip64 handling.

## Important APIs/Data Structures
- Important helpers are `filetime`, `check_exist_file`, `getFileCrc`, and `isLargeFile`.
- The main MiniZip APIs consumed are `zipOpen64` or `zipOpen2_64`, `zipOpenNewFileInZip3_64`, `zipWriteInFileInZip`, `zipCloseFileInZip`, and `zipClose`.
- The code also uses zlib's `crc32_z` to precompute CRCs required by traditional ZIP encryption.

## Control Flow
- Argument parsing chooses overwrite versus append mode, compression level, optional path stripping, and optional password, then normalizes the archive name to end in `.zip` when needed.
- For each source file, the program gathers timestamp metadata, computes the CRC if encryption is requested, detects whether Zip64 is needed from the file size, and derives the stored archive path based on the `-j` option.
- It then opens a new ZIP entry, streams the file contents into the archive in chunks, closes the entry, and finally closes the archive after processing all inputs.

## Dependencies
- The file depends on the public MiniZip zip API, libc file I/O, and platform-specific stat/time helpers for Windows or Unix-like systems.
- On Windows it depends on `fill_win32_filefunc64A` from `iowin32.h` to open the archive through native file callbacks.

## Integration Points
- This program is the most direct example of how external callers are supposed to create ZIP entries with metadata, compression settings, optional passwording, and Zip64 mode selection.
- Its use of `zipOpenNewFileInZip3_64` shows that the code expects the library layer to handle both ordinary deflate and stored entries under one API surface.

## Risks
- The CLI is demo-grade: it has only limited argument validation, performs interactive overwrite prompts, and uses traditional ZIP encryption rather than modern cryptography.
- Zip64 selection is based on source-file size probing, so correctness for special files or non-regular inputs depends on the surrounding platform behavior of `fseek` and `ftell` style calls.

## Test/Build Signals
- The neighboring `Makefile` builds this source into the `minizip` demo and uses it in the `test` target to create a sample archive before extracting it with `miniunz`.
- The explicit console messages for CRC calculation, large-file size, and archive creation provide strong manual debug signals when the program is run directly.
