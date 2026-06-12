# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.obs/symlink_status.pass.cpp

## Purpose
Tests `directory_entry::symlink_status`, ensuring it observes the link itself rather than the target.

## Important APIs/Data Structures
`directory_entry::symlink_status()`, `directory_entry::symlink_status(error_code&)`, `std::filesystem::symlink_status`, `file_status`, and `file_type`.

## Control Flow
The test verifies signatures and then checks entries for static files and symlinks, comparing the results to expected `file_status` classifications.

## Dependencies
Depends on `<filesystem>`, type traits, assertions, `filesystem_test_helper.h`, and symlink support. It is disabled before C++17.

## Integration Points
Complements `status.pass.cpp` and supports the predicate layer where symlink identity matters.

## Risks
Following symlinks here would erase the distinction between link and target. Error-code overloads must remain noexcept and accurately report unresolved paths.

## Test/Build Signals
A passing run confirms `file_type::symlink` is preserved for symlink paths and signatures match the standard.
