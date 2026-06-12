# Research: sources/gcc/libstdc++-v3/src/c++17/fs_dir.cc

## Purpose
This file implements the runtime behavior of `std::filesystem::directory_iterator`, `recursive_directory_iterator`, and the internal erase/remove-all traversal support built on top of them. It is the stateful directory-walking layer for libstdc++ filesystem.

## Important APIs/data structures
- `fs::_Dir : _Dir_base` extends the shared low-level directory handle with:
  `path`, current `directory_entry`, `advance`, `should_recurse`, `current`, `open_subdir`, `unlink`, and `rmdir`.
- Internal directory-option flags:
  `__directory_iterator_nofollow` prevents opening the initial path as a symlink.
  `__directory_iterator_filename_only` suppresses storing full parent paths to optimize `remove_all` when `unlinkat`-style operations are available.
- `recursive_directory_iterator::_Dir_stack : std::stack<_Dir>` stores traversal state, original root path for diagnostics, immutable options, and the `pending` recursion flag.
- Public iterator members implemented here:
  constructors, `operator*`, `operator++`, `increment`, `pop`, `disable_recursion_pending`, and internal `__erase`.

## Control flow
`directory_iterator` construction interprets options into `skip_permission_denied` and `nofollow`, opens an internal `_Dir`, advances once to materialize the first `directory_entry`, and either stores a shared `_Dir` or reports failure through `error_code` / exception.

`_Dir::advance` asks `_Dir_base` for the next native directory entry, resolves its name into a `path`, optionally captures cached file type from `dirent::d_type`, and refreshes `entry`. `should_recurse` lazily resolves type information when needed and decides whether the current entry is a directory or, if allowed, a directory symlink target.

`recursive_directory_iterator::increment` first checks whether recursion is still pending. If so and the current entry should recurse, it opens the child directory and pushes a new `_Dir` onto the stack. It then repeatedly advances the top directory; when exhausted, it pops upward until it finds another entry or the stack empties.

`pop` discards the current depth level and advances the new top frame to its next entry, again collapsing exhausted frames.

`__erase` powers `filesystem::remove_all`. It loops until it finds a removable target:
- for directories, it attempts to open the directory without following symlinks; non-empty directories recurse by pushing a child frame, empty ones are removed with `rmdir`.
- for non-directories, it calls `unlink`.
- on POSIX, an `unlink` failure for unknown cached type may be retried as a directory on `EPERM`/`EISDIR`.
After a successful removal, it advances within the current directory or pops exhausted frames. On error it moves `_M_dirs` out so it can still report `orig` and reconstructed `current_path()`.

## Dependencies
- Standard headers: `<filesystem>`, `<utility>`, `<stack>`, `<string.h>`, `<errno.h>`.
- Platform configuration from `<bits/largefile-config.h>`.
- Internal filesystem support header `../filesystem/dir-common.h`, which supplies `_Dir_base` and lower-level POSIX wrappers.
- POSIX directory/file-descriptor helpers such as `dirfd`, `openat`, and `unlinkat` when enabled by feature macros.

## Integration points
- Consumed by filesystem operations such as `copy` and `remove_all` that iterate directories.
- Shares internal `_Dir` state via `std::__shared_ptr`.
- Uses `directory_entry` cached type fields to avoid redundant status calls when possible.
- `recursive_directory_iterator::__erase` is explicitly documented as “Used to implement filesystem::remove_all.”

## Risks
- The file contains OS-specific optimizations around `dirfd`/`unlinkat`; behavior differs materially depending on feature availability.
- `filename_only` mode intentionally drops parent path strings, so error reporting depends on reconstructing paths from the stack.
- Removal logic has unavoidable TOCTTOU exposure on platforms lacking descriptor-relative operations, and even documents that Windows refresh-based type checking races.
- Iterator validity is tightly coupled to `_M_dir` / `_M_dirs` nullness; misuse routes to invalid-argument errors or exceptions.

## Test/build signals
- Many branches are gated by `_GLIBCXX_HAVE_DIRFD`, `_GLIBCXX_HAVE_OPENAT`, `_GLIBCXX_HAVE_UNLINKAT`, `_GLIBCXX_HAVE_STRUCT_DIRENT_D_TYPE`, and `_GLIBCXX_FILESYSTEM_IS_WINDOWS`.
- The implementation uses `__glibcxx_assert` to enforce assumptions such as successful subdirectory opening in erase recursion.
- Error behavior is dual-path throughout: `error_code` overloads keep iterators empty on failure, throwing overloads produce `filesystem_error` with operation-specific messages.
