# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.obs/last_write_time.pass.cpp

## Purpose
Tests `directory_entry::last_write_time` for files, symlinks, caching, and error handling.

## Important APIs/Data Structures
`directory_entry::last_write_time()`, `directory_entry::last_write_time(error_code&)`, free `std::filesystem::last_write_time`, `file_time_type`, `refresh`, and filesystem test helpers.

## Control Flow
After signature checks, the test observes known files, compares against the free function, changes or removes filesystem objects to check cached values, and exercises missing or inaccessible paths through throwing and `error_code` observers.

## Dependencies
Requires filesystem and symlink support, uses `assert_macros.h`, `filesystem_test_helper.h`, and skips pre-C++17 modes. Older built libraries are marked XFAIL.

## Integration Points
Verifies timestamp observation through `directory_entry`, which is also consumed by directory iteration and status caching.

## Risks
File timestamp precision and platform clocks can vary. The implementation must distinguish cached status from live refresh and must not leave stale `error_code` state on success.

## Test/Build Signals
Passing tests confirm timestamp equality with the free API and correct error reporting for missing or blocked files.
