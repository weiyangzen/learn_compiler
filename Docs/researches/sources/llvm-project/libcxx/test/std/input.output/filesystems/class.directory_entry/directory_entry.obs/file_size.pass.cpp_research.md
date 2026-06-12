# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.obs/file_size.pass.cpp

## Purpose
Validates `directory_entry::file_size` for cached and non-cached entries, regular files, symlinks, nonexistent paths, directories, and error-reporting overloads.

## Important APIs/Data Structures
`directory_entry::file_size()`, `directory_entry::file_size(error_code&)`, `std::filesystem::file_size`, `refresh`, `status`, `symlink_status`, `directory_options`, and helper fixtures for static files, directories, and symlinks.

## Control Flow
The test checks signatures, observes known static file sizes, removes files to distinguish cached from refreshed values, verifies symlink-to-file behavior, and exercises invalid file types and inaccessible paths through throwing and `error_code` paths.

## Dependencies
Depends on filesystem test helpers, assertion macros, symlink support, and libc++ XFAIL annotations for older built libraries and selected Android APIs.

## Integration Points
Protects the observer used by directory iteration and `directory_entry` caches. It integrates with the same backend status and size queries used by free `filesystem::file_size`.

## Risks
Size queries differ by file type and platform permission semantics. A regression can incorrectly report directory sizes, fail to clear `error_code`, or ignore cached status after a filesystem mutation.

## Test/Build Signals
Runtime assertions cover success values, exception/error-code behavior, and stale-cache expectations. Lit requires symlinks and excludes C++03-C++14.
