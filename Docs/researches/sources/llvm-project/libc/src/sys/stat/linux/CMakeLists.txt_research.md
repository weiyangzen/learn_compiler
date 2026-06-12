# Research: sources/llvm-project/libc/src/sys/stat/linux/CMakeLists.txt

## Purpose
This CMake file wires the sys/stat libc component into the LLVM libc build by declaring targets/subdirectories such as chmod, fchmod, fchmodat, mkdir, mkdirat, stat, lstat, fstat.

## Important APIs/Data Structures
- CMake targets/directives: add_entrypoint_object(chmod), add_entrypoint_object(fchmod), add_entrypoint_object(fchmodat), add_entrypoint_object(mkdir), add_entrypoint_object(mkdirat), add_entrypoint_object(stat), add_entrypoint_object(lstat), add_entrypoint_object(fstat), add_entrypoint_object(utimensat), add_header_library(kernel_statx).

## Control Flow
- The remaining flow is declarative: each `add_*` block names sources, headers, aliases, and dependency edges consumed by LLVM libc CMake macros.

## Dependencies
- No textual includes are present; dependencies are supplied externally by the CMake context or this file is itself the build context.
- CMake dependency labels include: `libc.hdr.types.mode_t`, `libc.hdr.fcntl_macros`, `libc.src.__support.OSUtil.linux.syscall_wrappers.chmod`, `libc.src.errno.errno`, `libc.hdr.types.mode_t`, `libc.src.__support.OSUtil.linux.syscall_wrappers.fchmod`, `libc.src.errno.errno`, `libc.hdr.types.mode_t`, `libc.src.__support.OSUtil.linux.syscall_wrappers.fchmodat`, `libc.src.errno.errno`, `libc.hdr.types.mode_t`, `libc.hdr.fcntl_macros`, `libc.src.__support.OSUtil.linux.syscall_wrappers.mkdir`, `libc.src.errno.errno`, `libc.hdr.types.mode_t`, `libc.src.__support.OSUtil.linux.syscall_wrappers.mkdirat`, `libc.src.errno.errno`, `libc.hdr.stdint_proxy`, plus 17 more.

## Integration Points
- Participates in the LLVM libc target graph for `sys/stat`; downstream entrypoint objects depend on the targets declared here by dotted local names or fully qualified `libc.*` names.

## Risks
- File-status wrappers must preserve struct layout, device-number encoding, timestamp width, and symlink-following semantics.
- Any missed failure branch would leave `libc_errno` stale or return the wrong POSIX sentinel.
- Build metadata drift can silently disconnect headers from implementations or select the wrong OS/architecture alias.

## Test/Build Signals
- Positive build signal: CMake can configure the listed target blocks and resolve all `DEPENDS` labels.

## Source Facts
- Source length: 122 lines.
- File type: `.txt` under `sys/stat`.
- Research scope: this report is based only on the listed source file contents.
