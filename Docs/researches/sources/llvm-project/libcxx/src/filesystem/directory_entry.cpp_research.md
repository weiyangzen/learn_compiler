# Research: sources/llvm-project/libcxx/src/filesystem/directory_entry.cpp

## Purpose
Implements `directory_entry` cache refresh for filesystem status, symlink status, file size, hard-link count, and last-write time.

## Important APIs/Data Structures
Defines `directory_entry::__do_refresh() noexcept` and uses `_RefreshNonSymlink`, `_RefreshSymlink`, and `_RefreshSymlinkUnresolved` cache states.

## Control Flow
The function lstat checks the path, optionally follows symlinks with stat, records status and symlink_status, then populates cached metadata when the target exists.

## Dependencies
Depends on filesystem, system_error, `file_descriptor.h`, `posix_compat.h`, and `time_utils.h`. Direct includes observed in the file include `__config`, `cstdint`, `filesystem`, `system_error`, `file_descriptor.h`, `posix_compat.h`, `time_utils.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`.

## Integration Points
Used by directory iteration and user calls that refresh or query cached directory_entry metadata.

## Risks
Symlink handling and error-code preservation are subtle; stale cache values can misrepresent filesystem state; platform stat differences matter.

## Test/Build Signals
Filesystem directory_entry tests and platform filesystem builds validate it.
