# Research: sources/llvm-project/libcxx/src/filesystem/posix_compat.h

## Purpose
This header provides a POSIX-like compatibility surface for filesystem operations. On POSIX it mostly imports system functions into `std::filesystem::detail`; on Windows it implements equivalent wrappers around Win32 APIs while preserving POSIX-style names and return conventions.

## Important APIs and Data Structures
The Windows branch defines `LIBCPP_REPARSE_DATA_BUFFER`, POSIX mode macros, `WinHandle`, `stat_handle`, `stat_file`, `stat`, `lstat`, `fstat`, `mkdir`, `symlink_file`, `symlink_dir`, `link`, `remove`, `ftruncate`, `truncate`, `rename`, `chdir`, `StatVFS`, `statvfs`, `getcwd`, `realpath`, `fchmodat`, `fchmod`, and `readlink`. It also defines `AT_FDCWD`, `AT_SYMLINK_NOFOLLOW`, `ModeT`, `SSizeT`, and `MAX_SYMLINK_SIZE`.

The POSIX branch forwards functions such as `symlink`, `chdir`, `fchmod`, `fstat`, `getcwd`, `lstat`, `mkdir`, `readlink`, `realpath`, `remove`, `rename`, `stat`, `statvfs`, and `truncate`, while defining `O_BINARY` as zero and type aliases for `StatVFS`, `ModeT`, and `SSizeT`.

## Control Flow
Windows status collection opens files with `WinHandle`, queries basic, standard, and by-handle file information, maps attributes to mode bits, detects symlinks through reparse tags, and fills the custom `StatT`. Path mutation wrappers translate to `CreateDirectoryW`, `CreateSymbolicLinkW`, `CreateHardLinkW`, `SetFileInformationByHandle`, `MoveFileExW`, and related APIs.

`realpath` on Windows opens a handle, calls `GetFinalPathNameByHandleW`, grows its buffer if needed, and strips `\\?\` prefixes into conventional path forms. `readlink` opens the reparse point, reads the reparse buffer, validates offsets and tags, and copies either print or substitute name into the caller buffer.

## Dependencies
The header depends on `error.h`, `time_utils.h`, `<filesystem>`, and platform system headers. Windows code uses Win32 file, reparse-point, handle, and disk-space APIs. POSIX code depends on standard Unix headers for stat, chmod, truncation, links, and filesystem statistics.

## Integration Points
`operations.cpp` calls this layer for all portable filesystem effects. `file_descriptor.h` and `time_utils.h` share `StatT`, `ModeT`, and time structures with these wrappers. Error reporting depends on callers using `detail::get_last_error()` rather than raw `errno` or `GetLastError` in cross-platform code.

## Risks
Windows emulation is not a perfect POSIX clone: permissions are reduced mostly to read-only attribute handling, symlink creation may require fallback without unprivileged flags, and file identity is synthesized from volume and file index information. Reparse buffer parsing must validate byte offsets carefully. The POSIX branch depends on host libc behavior, while Windows wrappers must preserve `-1` return conventions for callers.

## Test and Build Signals
Build signals are strongest from compiling both Windows and POSIX variants. Tests should cover symlink and directory symlink creation, hard links, readlink on valid and invalid reparse points, permission changes through symlinks and targets, stat identity equivalence, realpath prefix stripping, remove semantics, disk-space reporting, and current-directory handling.
