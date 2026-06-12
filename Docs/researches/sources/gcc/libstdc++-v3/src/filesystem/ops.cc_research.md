# Research: sources/gcc/libstdc++-v3/src/filesystem/ops.cc

## Purpose
Implements the experimental filesystem TS operational API: path canonicalization, copy/copy_file, symlink and hard-link creation, directory creation, status queries, timestamp queries, deletion, rename, temp directory lookup, and related runtime behaviors.

## Important APIs/Data Structures
Exported entry points include `fs::absolute`, `canonical`, `copy`, `copy_file`, `copy_symlink`, `create_directories`, `create_directory`, `create_directory_symlink`, `create_hard_link`, `create_symlink`, `current_path`, `equivalent`, `file_size`, `hard_link_count`, `is_empty`, `last_write_time`, `permissions`, `read_symlink`, `remove`, `remove_all`, `rename`, `resize_file`, `space`, `status`, `symlink_status`, `system_complete`, and `temp_directory_path`. Internally it relies on helpers like `is_dot`, `is_dotdot`, `equiv_files`, `create_dir`, and the low-level machinery declared in `ops-common.h`.

## Control Flow
Most functions follow the standard libstdc++ dual-path pattern: an `error_code&` core implementation plus a throwing wrapper. Control flow typically starts with `stat`/`lstat`, converts results to `file_status`, then dispatches by file kind and requested options. `canonical` resolves a base path, then walks components while collapsing `.` and `..` and expanding symlinks with a loop bound. `copy` branches on symlink/regular-file/directory status and option bits, with recursive directory copies feeding back into `copy` via `directory_iterator`.

## Dependencies
It depends on `<experimental/filesystem>`, `<filesystem>`, `<functional>`, `<stack>`, `<ostream>`, `<errno.h>`, `<sys/stat.h>`, `<sys/statvfs.h>`, optional POSIX link/symlink APIs, and the `ops-common.h` wrapper layer. Host-specific behavior is heavily steered by configuration macros and platform headers.

## Integration Points
This file is the runtime implementation behind the filesystem TS surface exported by libstdc++. It integrates with path parsing in `path.cc`, error-code translation in `ops-common.h`, and the configured host syscall surface. The semantics here directly determine observable behavior for filesystem users and testcases.

## Risks
The largest risks are correctness mismatches across platforms and option combinations: symlink handling, recursion cutoffs, race windows between status checks and action, partial support on targets without particular syscalls, and subtle differences between throwing and `error_code` overloads. Recursive copy/remove behavior is especially sensitive to status changes during traversal.

## Test/Build Signals
This production source has no local dg directives. Build/test signal is indirect: it must compile across supported hosts, and the surrounding filesystem tests will fail if these implementations mishandle status classification, permission propagation, symlink rules, or path canonicalization.
