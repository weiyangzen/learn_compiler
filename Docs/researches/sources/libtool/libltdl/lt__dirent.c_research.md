# Research: sources/libtool/libltdl/lt__dirent.c

## Purpose
This file supplies a Windows-only emulation of the POSIX `opendir`/`readdir`/`closedir` API so libltdl can scan directories through one code path in `ltdl.c`.

## Important APIs/Data Structures
- `DIR *opendir(const char *path)`.
- `struct dirent *readdir(DIR *entry)`.
- `void closedir(DIR *entry)`.
- The `DIR` structure and `struct dirent` layout are declared in `lt__dirent.h` and include:
  - Win32 search handle `hSearch`.
  - `WIN32_FIND_DATA` storage.
  - `firsttime` boolean.
  - Embedded `file_info` with `d_name` and `d_namlen`.

## Control Flow
- All implementation is gated under `#if defined __WINDOWS__`.
- `opendir` builds a search specification into a fixed buffer, first trying `path + "\\"`; if that fails it retries with `"\\*.*"`. On success it allocates and initializes a `DIR` object around `FindFirstFile`.
- `readdir` returns `NULL` for null handles, advances the enumeration with `FindNextFile` after the first record, copies the Win32 filename into `file_info.d_name` using `lt_strlcpy`, computes `d_namlen`, and returns a pointer to the embedded `struct dirent`.
- `closedir` closes the Win32 search handle and frees the `DIR` wrapper.

## Dependencies
- Internal headers: `lt__private.h`, `lt__dirent.h`.
- Assertions from `<assert.h>`.
- Win32 APIs exposed through the private/header layer: `FindFirstFile`, `FindNextFile`, `FindClose`, `INVALID_HANDLE_VALUE`, `TRUE`.
- String helpers from `lt__strl.c`: `lt_strlcpy`, `lt_strlcat`.

## Integration Points
- `ltdl.c`'s `list_files_by_dir` and ultimately `lt_dlforeachfile` depend on these APIs for platform-neutral directory enumeration.
- `lt__dirent.h` must make the Windows emulation type-compatible with the POSIX-style usage sites in `ltdl.c`.
- The string-bounded copy helpers are shared with this file to avoid buffer overflows while constructing Win32 search paths and file names.

## Risks
- The fixed `LT_FILENAME_MAX` buffer can reject long paths by returning `NULL`; there is no dynamic fallback.
- The first attempt uses a bare trailing backslash before retrying with `*.*`; behavior depends on Win32 filename matching semantics.
- Only Windows builds receive this implementation; behavior on other platforms comes from the system headers, so cross-platform bugs can hide.

## Test/Build Signals
- `ltdl.mk` lists this file under `EXTRA_DIST` rather than always-compiling sources, indicating it is conditionally compiled based on platform configuration.
- `ltdl.c` assumes POSIX-like semantics from `opendir`/`readdir`, so successful Windows builds are a portability signal for this shim.
