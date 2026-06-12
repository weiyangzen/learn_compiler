# Research: sources/gcc/zlib/contrib/minizip/miniunz.c

## Purpose
- This file implements the `miniunz` command-line demo program for listing and extracting ZIP archives through the MiniZip unzip API.
- It is both an example consumer of `unzip.c` and a basic end-user utility for inspecting archive contents, extracting everything, or extracting one named entry.

## Important APIs/Data Structures
- Key helper routines are `change_file_date`, `mymkdir`, `makedir`, `do_list`, `do_extract_currentfile`, `do_extract`, and `do_extract_onefile`.
- The program consumes public unzip APIs such as `unzOpen64`, `unzOpen2_64`, `unzGetGlobalInfo64`, `unzGetCurrentFileInfo64`, `unzGoToNextFile`, `unzLocateFile`, `unzOpenCurrentFilePassword`, `unzReadCurrentFile`, and `unzCloseCurrentFile`.
- On Windows it also integrates the `fill_win32_filefunc64A` back-end from `iowin32.h`.

## Control Flow
- Argument parsing sets list/extract mode, overwrite behavior, optional password, and optional extraction directory, then opens the archive with either the default 64-bit stdio path or the Win32 callback path.
- Listing mode iterates through every central-directory entry, queries metadata, classifies the compression method, and prints a formatted summary row.
- Extraction mode opens the current file, conditionally prompts before overwrite, creates parent directories when needed, streams bytes with `unzReadCurrentFile`, restores the stored timestamp, and repeats until all entries or the requested file are processed.

## Dependencies
- The file depends on the public MiniZip unzip API, libc file and directory functions, and on platform-specific timestamp and directory helpers for Windows or Unix-like systems.
- Its large-file support is driven by the same `fopen64`/`ftello64`/`fseeko64` macro policy used elsewhere in MiniZip.

## Integration Points
- This program is the principal consumer of the APIs declared in `unzip.h`, so it demonstrates how callers are expected to traverse archive entries and stream file contents.
- It also acts as a smoke-test client for `iowin32.c` on Windows and for `ioapi.c` on other platforms.

## Risks
- The path-sanitization logic is only partial: it strips leading `/` and `.` characters and tries to detect `..`, but it is not a strong archive path traversal defense by modern standards.
- Interactive overwrite prompts and direct filesystem writes make it a demo utility, not a hardened extraction tool suitable for hostile archives.

## Test/Build Signals
- The top-level `main` function and help text make this file an executable demo rather than a library unit, and the neighboring `Makefile` explicitly builds it.
- The hand-written `test` target in `contrib/minizip/Makefile` exercises this program by listing and extracting a sample archive, which is the clearest automated signal for the file.
