# Research: sources/llvm-project/libc/src/sys/statvfs/linux/statfs_utils.h

## Purpose
This header declares the LLVM libc sys/statvfs entrypoint interface for linux_statfs, linux_fstatfs, statfs_to_statvfs, exposing the internal wrapper used by generated public headers and platform implementations.

## Important APIs/Data Structures
- Primary functions: `linux_statfs` (inline/helper) returns `cpp::optional<LinuxStatFs>` with parameters `const char *path`; `linux_fstatfs` (inline/helper) returns `cpp::optional<LinuxStatFs>` with parameters `int fd`; `statfs_to_statvfs` (inline/helper) returns `struct statvfs` with parameters `const LinuxStatFs &in`.
- Data structures: structs `statvfs`; type aliases/typedefs are present.

## Control Flow
- Include guards prevent duplicate definitions; includes establish required public types and support macros before declarations are visible.
- No runtime path is implemented here; callers compile against declarations and link to the platform object selected by CMake.
- Inline helper code executes in callers and therefore must preserve errno and ABI behavior without a separate object target.

## Dependencies
- Local LLVM libc/support includes: `include/llvm-libc-types/struct_statvfs.h`, `src/__support/CPP/optional.h`, `src/__support/OSUtil/syscall.h`, `src/__support/libc_errno.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`.
- System/public includes: `asm/statfs.h`, `sys/syscall.h`.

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
- Source length: 97 lines.
- File type: `.h` under `sys/statvfs`.
- Research scope: this report is based only on the listed source file contents.
