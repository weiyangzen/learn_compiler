# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.obs/hard_link_count.pass.cpp

## Purpose
Validates `directory_entry::hard_link_count` for files, symlinks, invalid paths, non-regular entries, and error propagation.

## Important APIs/Data Structures
`directory_entry::hard_link_count()`, `directory_entry::hard_link_count(error_code&)`, free `std::filesystem::hard_link_count`, `create_hard_link`, `refresh`, and the filesystem test environment helpers.

## Control Flow
The test checks signatures, creates or uses files with known link counts, compares observer values with the free function, mutates filesystem state to exercise caching, and verifies throwing versus `error_code` paths for bad or inaccessible entries.

## Dependencies
Depends on filesystem support, assertion macros, `filesystem_test_helper.h`, symlink capability, and lit XFAIL annotations for older built libraries and some Android APIs.

## Integration Points
Connects `directory_entry` metadata caching to the platform link-count backend used by standard free functions.

## Risks
Hard-link behavior is filesystem- and platform-dependent. Incorrect cache refresh or error clearing can hide stale link counts or misreport unsupported file types.

## Test/Build Signals
Runtime success confirms link counts match expected values and that invalid observations produce standard-compatible exceptions or error codes.
