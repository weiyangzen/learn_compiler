# Research: sources/llvm-project/libcxx/src/filesystem/operations.cpp

## Purpose
This file implements most out-of-line `std::filesystem` operations for libc++: absolute and canonical path resolution, recursive copy, file copying, directory and symlink creation, current path access, equivalence, file size and link count queries, emptiness checks, last-write-time get/set, permission changes, symlink reading, remove/remove_all, rename, resize, space, status, temporary directory selection, and weak canonicalization. It is the central bridge between the public `<filesystem>` API and lower-level POSIX/Windows compatibility helpers.

## Important APIs and Data Structures
The main exported internal APIs are `__absolute`, `__canonical`, `__copy`, `__copy_file`, `__copy_symlink`, `__create_directories`, `__create_directory`, `__create_directory_symlink`, `__create_hard_link`, `__create_symlink`, `__current_path`, `__equivalent`, `__file_size`, `__hard_link_count`, `__fs_is_empty`, `__last_write_time`, `__permissions`, `__read_symlink`, `__remove`, `__remove_all`, `__rename`, `__resize_file`, `__space`, `__status`, `__symlink_status`, `__temp_directory_path`, and `__weakly_canonical`.

Important helper types include `ErrorHandler<T>` for dual throwing/error-code reporting, `detail::StatT` and `TimeSpec` from the filesystem compatibility layer, `detail::FileDescriptor` for status-carrying file descriptors, `PathParser` for weak canonicalization, and `space_info`/`file_status`/`copy_options` from `<filesystem>`. The file-copy path selects one of `copy_file_range`, `sendfile`, `copyfile`, or fstream copying at compile time.

## Control Flow
Path resolution starts with `__do_absolute`, which returns absolute inputs unchanged or joins the current path with a relative input. `__canonical` then calls the platform `realpath` wrapper and reports failures through `ErrorHandler`.

`__copy` performs status collection on source and destination, applies the `copy_options` policy, and dispatches to symlink, file, directory, hard-link, or recursive directory logic. `__copy_file` opens source and destination using `FileDescriptor`, validates regular files and same-file hazards, evaluates `skip_existing`, `update_existing`, and `overwrite_existing`, then copies data after a race check on the destination inode. Recursive copy uses `directory_iterator` and marks recursive calls with `copy_options::__in_recursive_copy`.

The remaining operations mostly follow a status-check, syscall-wrapper, error-reporting pattern. `__remove_all` has two implementations: a portable iterator-based recursion for Windows/MVS and an `openat`/`fdopendir`/`unlinkat` recursion elsewhere to reduce symlink race exposure. `__weakly_canonical` walks backward through path components until it finds an existing prefix, canonicalizes that prefix, appends the non-existing suffix, and lexically normalizes the result.

## Dependencies
This file depends on libc++ headers for algorithms, assertions, iterators, vectors, strings, system errors, and `<filesystem>`. Local dependencies are `error.h`, `file_descriptor.h`, `path_parser.h`, `posix_compat.h`, and `time_utils.h`. Platform dependencies include Windows APIs, POSIX directory/stat APIs, `copy_file_range`, `sendfile`, Apple `copyfile`, `utimes`/`utimensat`, `statvfs`, and environment variables for temporary directory lookup.

## Integration Points
The public `std::filesystem` functions delegate to these `__`-prefixed implementations. `directory_iterator` is used for recursive copy and portable removal. The file descriptor abstraction and `posix_*` status helpers must agree on `StatT`, file identity, mode, and error translation. Time operations integrate with `time_utils.h`, while path decomposition in `__weakly_canonical` depends on `PathParser` and `path::lexically_normal`.

## Risks
The file has many platform-specific branches, so behavior can drift between POSIX, Windows, Apple, Linux, FreeBSD, Android, and no-localization builds. Copying has partial-write risks: a failed copy can leave a newly created destination behind, as noted by a FIXME. `__last_write_time` has a race when `utimensat` is unavailable because it must stat access time before setting modification time. Recursive removal intentionally avoids some races only on platforms with `openat`; iterator fallback remains weaker. Permission handling for symlinks depends on `fchmodat` support and reports unsupported otherwise.

## Test and Build Signals
Build coverage must compile both POSIX and Windows branches, and feature combinations for `copy_file_range`, `sendfile`, `copyfile`, fstream fallback, and no-localization builds. Behavioral tests should cover copy options, symlink options, same-file detection, recursive copy, directory creation with attributes, `remove_all` through symlinks, temp directory environment fallback, file time range errors, permissions with `nofollow`, and weak canonicalization with missing suffixes.
