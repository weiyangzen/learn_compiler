# Research: sources/llvm-project/libc/include/llvm-libc-macros/linux/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/linux/CMakeLists.txt` is the linux platform macro-header registry for LLVM libc's generated include tree.

## Important APIs and Data Structures

The important build APIs are the registered header targets `error_number_macros`, `fcntl_macros`, `poll-macros`, `sched_macros`, `sys_epoll_macros`, `sys_ioctl_macros`, `sys_ipc_macros`, `sys_personality_macros`, `sys_random_macros`, `sys_sem_macros`, `sys_socket_macros`, `sys_wait_macros`, `time_macros`, `sys_resource_macros`, `sys_stat_macros`, `sys_time_macros`, `unistd_macros`, `signal_macros`, `termios_macros`. The source headers named in the registration include `error-number-macros.h`, `fcntl-macros.h`, `poll-macros.h`, `sched-macros.h`, `sys-epoll-macros.h`, `sys-ioctl-macros.h`, `sys-ipc-macros.h`, `sys-personality-macros.h`, `sys-random-macros.h`, `sys-sem-macros.h`, `sys-socket-macros.h`, `sys-wait-macros.h`, `time-macros.h`, `sys-resource-macros.h`, `sys-stat-macros.h`, `sys-time-macros.h`, and 3 more.

## Control Flow

CMake registers the platform-specific macro headers in this directory so the top-level macro registry can depend on them when `LIBC_TARGET_OS` selects this platform.

## Dependencies

Dependencies are expressed through `DEPENDS` lists such as none declared and through build variables like `LIBC_TARGET_OS`, `LIBC_TARGET_ARCHITECTURE`, and `LIBC_TYPES_TIME_T_IS_32_BIT` when present.

## Integration Points

These targets are consumed by HdrGen and by other include targets using CMake target names such as `libc.include.llvm-libc-macros.*` or local `.type` dependencies.

## Risks

Incorrect target names or missing dependency edges can make generated headers compile only in lucky include orders. Platform-specific replacements are especially sensitive because the top-level registry changes behavior when an OS-specific target exists.

## Test/Build Signals

Build signals are CMake configuration completing with the expected header targets and downstream generated headers depending on the correct macro/type targets. Test signals include clean incremental rebuilds after changing a registered header and successful multi-target configuration.
