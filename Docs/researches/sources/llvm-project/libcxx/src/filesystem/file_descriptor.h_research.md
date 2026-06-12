# Research: sources/llvm-project/libcxx/src/filesystem/file_descriptor.h

## Purpose
Defines private filesystem descriptor/status helpers used by file and directory operations.

## Important APIs/Data Structures
`FileDescriptor` RAII wrapper, status conversion helpers, POSIX/Windows readdir/stat wrappers, file size/resize/permission helpers, and time extraction utilities.

## Control Flow
Callers open a path into `FileDescriptor`, operate on the native fd/handle, convert native stat data to `file_status`, and close automatically.

## Dependencies
Depends on filesystem, system_error, path string types, `error.h`, `posix_compat.h`, `time_utils.h`, and platform headers for dirent/fcntl/stat/unistd or Windows. Direct includes observed in the file include `__config`, `cstdint`, `filesystem`, `string_view`, `system_error`, `utility`, `error.h`, `posix_compat.h`, `time_utils.h`, `windows.h`. Notable gates/macros include `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`, `_LIBCPP_WIN32API`.

## Integration Points
Shared by directory_entry, directory_iterator, and other filesystem implementation files.

## Risks
Native descriptor lifetime, status conversion, symlink-vs-target behavior, and permission/time translation are platform-sensitive.

## Test/Build Signals
Filesystem operation tests across POSIX and Windows validate this helper layer.
