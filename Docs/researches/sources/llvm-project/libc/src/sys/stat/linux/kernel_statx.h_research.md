# Research: sources/llvm-project/libc/src/sys/stat/linux/kernel_statx.h

## Purpose
This header declares the LLVM libc sys/stat entrypoint interface for statx, exposing the internal wrapper used by generated public headers and platform implementations.

## Important APIs/Data Structures
- Primary functions: `statx` (inline/helper) returns `int` with parameters `int dirfd, const char *__restrict path, int flags, struct stat *__restrict statbuf`.
- Data structures: structs `stat`, `statx_buf`, `statx_timestamp`.

## Control Flow
- Include guards prevent duplicate definitions; includes establish required public types and support macros before declarations are visible.
- No runtime path is implemented here; callers compile against declarations and link to the platform object selected by CMake.
- Inline helper code executes in callers and therefore must preserve errno and ABI behavior without a separate object target.

## Dependencies
- Local LLVM libc/support includes: `hdr/stdint_proxy.h`, `src/__support/OSUtil/linux/syscall_wrappers/statx.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `hdr/types/struct_stat.h`.
- System/public includes: `linux/kdev_t.h`.

## Integration Points
- Included by the matching platform implementation and by generated libc entrypoint wiring; the declaration must stay synchronized with public headers and CMake target names.
- The function names here are the integration boundary between LLVM libc internal namespace entrypoints and externally visible libc symbols.

## Risks
- File-status wrappers must preserve struct layout, device-number encoding, timestamp width, and symlink-following semantics.
- Any missed failure branch would leave `libc_errno` stale or return the wrong POSIX sentinel.

## Test/Build Signals
- Positive build signal: the header is self-consistent under include-guard use and the matching implementation can include it without missing type definitions.
- Functional tests should exercise the declared libc entrypoint through public headers, verifying both success and documented failure cases.

## Source Facts
- Source length: 107 lines.
- File type: `.h` under `sys/stat`.
- Research scope: this report is based only on the listed source file contents.
