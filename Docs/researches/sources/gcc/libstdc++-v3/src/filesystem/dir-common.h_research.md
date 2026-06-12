# Research: sources/gcc/libstdc++-v3/src/filesystem/dir-common.h

## Purpose
This header supplies the platform abstraction and low-level directory-stream helper machinery shared by filesystem directory iteration code.

## Important APIs/Data Structures
- Namespace `std::filesystem::__gnu_posix`
- Platform-adapted `char_type`, `DIR`, `dirent`, `opendir`, `readdir`, `closedir`
- `is_permission_denied_error(int)`
- `_Dir_base` and nested `_At_path`
- `_Dir_base::advance`, `openat`, `set_close_on_exec`, `is_dot_or_dotdot`
- `get_file_type(const dirent&)`

## Control Flow
Key helper flows:
1. Platform preprocessor branches choose Windows, POSIX, or stub directory APIs.
2. `_At_path` packages a full pathname plus optional directory FD and relative offset for `openat`-style APIs.
3. `_Dir_base` constructor opens a directory and translates errors, optionally suppressing permission-denied failures.
4. `advance()` calls `readdir`, skips `"."` and `".."`, distinguishes EOF from real errors, and reports permission-denied as ignorable when requested.
5. `openat()` prefers `openat`/`fdopendir` plus `O_NOFOLLOW` and close-on-exec handling where available, otherwise falls back to plain `opendir`.
6. `get_file_type()` maps `dirent.d_type` values to filesystem `file_type` enums when supported.

## Dependencies
- `<stdint.h>`, `<string.h>`, `<errno.h>`
- Optional `<wchar.h>`, `<sys/types.h>`, `<dirent.h>`, `<fcntl.h>`, `<unistd.h>`
- Filesystem namespace macros supplied by includers

## Integration Points
- Included by `dir.cc` after defining namespace macros for the experimental/filesystem implementation.
- Provides the portability layer between filesystem iterators and host directory APIs.

## Risks
- Heavy dependence on platform feature macros and syscall availability.
- Race-avoidance behavior depends on `O_NOFOLLOW` and `openat`; weaker platforms get weaker guarantees.
- Error translation rules directly affect iterator semantics.

## Test/Build Signals
- Build-time macro combinations are crucial: `_GLIBCXX_HAVE_DIRENT_H`, `_GLIBCXX_HAVE_OPENAT`, `_GLIBCXX_HAVE_FDOPENDIR`, `_GLIBCXX_FILESYSTEM_IS_WINDOWS`, and `_GLIBCXX_HAVE_STRUCT_DIRENT_D_TYPE`.
- Validation should cover permission-denied suppression, dot-entry skipping, symlink/race-sensitive opens, and file-type inference from `d_type`.
