# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_libc_test.cpp

## Purpose
This file tests sanitizer internal libc and file wrappers, ensuring runtimes can use internal implementations consistently across supported platforms.

## Important APIs/Data Structures
It exercises `internal_memmove`, `mem_is_zero`, file wrappers (`OpenFile`, `WriteToFile`, `ReadFromFile`, `CloseFile`, `FileExists`, `DirExists`), stat wrappers, `ReadFileToBuffer`, `ReadFileToVector`, string helpers (`internal_strlcpy`, `internal_strlcat`, `internal_strchr`, `internal_strchrnul`), wide string helpers, `MapWritableFileToMemory`, and `ReportFile`.

## Control Flow
Tests create temporary files, write/read contents, compare stat sizes, guard against fstat buffer overrun, parameterize file reads over many sizes, validate string truncation semantics, check wide string lengths, map a file at an offset on POSIX non-Apple platforms, and verify report path handling.

## Dependencies
The file uses sanitizer common, file, libc, platform, and POSIX headers, plus host libc for temporary file setup. Windows and POSIX paths are selected by preprocessor guards.

## Integration Points
These wrappers are foundational for sanitizer runtimes that avoid direct libc calls in signal-sensitive or early-startup contexts.

## Risks
Temporary path behavior differs by platform, especially Android `TMPDIR` and Windows APIs. File-system and mmap tests can be sensitive to permissions and host environment.

## Test/Build Signals
Passing signals that internal memory, string, file, stat, mmap, and reporting helpers behave consistently enough for sanitizer runtime use.
