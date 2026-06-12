# Research: sources/llvm-project/libc/src/__support/File/CMakeLists.txt

## Purpose
Defines build targets for libc's platform-independent file and directory support, then wires platform-specific aliases when an OS subdirectory exists.

## Important APIs/Data Structures
The build file creates object libraries `file`, `dir`, `platform_file`, and conditionally `platform_dir`. It depends on mutex availability and skips all file support for GPU targets.

## Control Flow
CMake first returns early if mutex support is missing or the target OS is GPU. It adds generic `file` and `dir` libraries, returns if the OS-specific folder is absent, adds that subdirectory, then aliases the OS-specific file and dir targets.

## Dependencies
Dependencies include stdio and wchar headers, `realloc`, `off_t`, `wchar_t`, `wint_t`, libc mutex/new/span/error support, wchar conversion helpers, memory utilities, and errno macros.

## Integration Points
Higher-level stdio and dirent implementations depend on `libc.src.__support.File.file`, `dir`, and the platform aliases to get generic buffering plus OS I/O.

## Risks
The whole subsystem is silently skipped without mutex support. Platform aliases assume target naming conventions such as `${LIBC_TARGET_OS}.file` and `${LIBC_TARGET_OS}.${LIBC_TARGET_OS}_dir`. Missing platform dir support returns before alias creation.

## Test/Build Signals
Build signals include target existence for mutex-enabled non-GPU platforms, correct alias resolution for Linux, and skipped targets for GPU or unsupported OS directories.
