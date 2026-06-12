# Research: sources/llvm-project/libcxx/src/filesystem/filesystem_error.cpp

## Purpose
Builds the cached `what()` string for `std::filesystem::filesystem_error`.

## Important APIs/Data Structures
Defines `filesystem_error::__create_what(int __num_paths)`.

## Control Flow
The function combines the base system_error text with zero, one, or two path arguments using filesystem formatting helpers.

## Dependencies
Depends on filesystem, system_error, shared_ptr internals, unreachable helper, and `format_string.h`. Direct includes observed in the file include `__config`, `__memory/shared_ptr.h`, `__utility/unreachable.h`, `filesystem`, `system_error`, `format_string.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`.

## Integration Points
Used by filesystem_error constructors so `what()` remains stable after construction.

## Risks
Path formatting differs for narrow/wide path character types; message layout is observable in tests.

## Test/Build Signals
filesystem_error constructor and what-message tests validate it.
