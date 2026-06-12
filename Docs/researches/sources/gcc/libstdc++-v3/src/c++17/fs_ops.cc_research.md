# Research: sources/gcc/libstdc++-v3/src/c++17/fs_ops.cc

## Purpose
This file implements the bulk of `std::filesystem` operational APIs in libstdc++: path resolution, copy operations, directory creation, current-directory access, metadata queries, permission and timestamp updates, removal, renaming, file sizing, free-space queries, status lookup, temporary-directory discovery, and weak canonicalization.

## Important APIs/data structures
- Public filesystem functions implemented here include `absolute`, `canonical`, `copy`, `copy_file`, `copy_symlink`, `create_directories`, `create_directory`, `create_*link`, `current_path`, `equivalent`, `file_size`, `hard_link_count`, `is_empty`, `last_write_time`, `permissions`, `proximate`, `read_symlink`, `relative`, `remove`, `remove_all`, `rename`, `resize_file`, `space`, `status`, `symlink_status`, `temp_directory_path`, and `weakly_canonical`.
- Internal helpers:
  `is_dot`, `is_dotdot` for lexical path components.
  `free_as_in_malloc` and `char_ptr` for `malloc`/`free`-managed buffers.
  `internal_file_clock` bridges filesystem timestamp representation.
  `create_dir` centralizes directory creation from permissions.
  `do_stat` abstracts simple `stat`-based attribute extraction.
  `equiv_files` compares file identity using POSIX device/inode or Windows handle metadata.
  `auto_win_file_handle` is a Windows RAII handle wrapper used by equivalence and link-count logic.

## Control flow
Most throwing overloads simply delegate to `error_code` versions and then throw `filesystem_error` on failure.

Path resolution starts with `absolute`, which validates empty paths, fast-paths already-absolute paths, and otherwise combines with the current directory or uses `GetFullPathNameW` on Windows. `canonical` first calls `absolute`, then either uses `realpath` or manually walks path components, handling `.`, `..`, and symlink expansion with a 40-link loop cap.

`copy` is the main operation dispatcher. It gathers source and destination statuses (optionally via `lstat`), rejects equivalent/self or unsupported “other” file types, then branches by source type and copy options:
- symlink: skip, copy symlink, or report invalid argument.
- regular file: directory-only no-op, symlink creation, hard-link creation, or `do_copy_file`.
- directory: optionally recursive, creating the destination and descending with `directory_iterator`.

Directory creation climbs upward collecting missing path components into a stack, validates existing prefixes, then creates the missing directories from top to bottom.

Query functions (`file_size`, `hard_link_count`, `last_write_time`, `status`, `symlink_status`) use direct `stat`/`lstat` or Windows handle APIs, convert into filesystem-domain results, and normalize not-found behavior.

`remove_all` constructs a `recursive_directory_iterator` with the internal nofollow and filename-only bits, iteratively invokes `dir.__erase()` to delete descendants, then removes the root path itself.

`weakly_canonical` finds the longest existing prefix of the input path, canonicalizes only that prefix, appends the remaining non-existing components, and finally applies `lexically_normal`.

## Dependencies
- Standard headers: `<filesystem>`, `<functional>`, `<ostream>`, `<stack>`, `<stdlib.h>`, `<stdio.h>`, `<errno.h>`, `<limits.h>`.
- Platform headers conditionally include `fcntl.h`, `sys/stat.h`, `sys/statvfs.h`, `utime.h`, and Windows APIs.
- Internal support header `../filesystem/ops-common.h` supplies lower-level helpers such as `do_copy_file`, `do_space`, `make_file_status`, `file_time`, temp-dir lookup, POSIX wrappers, and errno classification.
- Integrates with iterators implemented in `fs_dir.cc` through `directory_iterator` and `recursive_directory_iterator`.

## Integration points
- This file is the central implementation layer used by the public `<filesystem>` API.
- It delegates path parsing/comparison behavior to `fs::path` methods such as `lexically_normal`, `lexically_relative`, and `lexically_proximate`.
- `remove_all` depends on the internal iterator erase support from `recursive_directory_iterator::__erase`.
- Several operations rely on shared low-level helpers from `ops-common.h`, so this file acts as the high-level policy and error-translation layer rather than the raw syscall layer.

## Risks
- The implementation is heavily feature-macro and platform dependent; behavior can differ substantially between POSIX, Windows, and reduced libc configurations.
- Several operations have TOCTTOU windows because status checks and mutation syscalls are separated.
- `copy` has many option interactions and special cases around symlinks, recursion, and file identity; regression risk is high when changing dispatch order.
- Canonicalization and weak canonicalization mix lexical and filesystem queries, so broken symlinks or racing directory trees can produce subtle edge behavior.
- Some branches return `function_not_supported`, meaning build-time capability changes alter the observable API surface.

## Test/build signals
- Many code paths are guarded by `_GLIBCXX_HAVE_SYS_STAT_H`, `_GLIBCXX_USE_REALPATH`, `_GLIBCXX_USE_GETCWD`, `_GLIBCXX_USE_UTIMENSAT`, `_GLIBCXX_FILESYSTEM_IS_WINDOWS`, and similar macros.
- Assertions and comments reference specific resolved defect reports and bug workarounds, signaling compatibility-sensitive behavior.
- Error handling is consistently split between throwing and `error_code` overloads, so tests need to cover both result channels.
