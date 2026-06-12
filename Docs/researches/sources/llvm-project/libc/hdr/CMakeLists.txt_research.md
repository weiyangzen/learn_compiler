# Research: sources/llvm-project/libc/hdr/CMakeLists.txt

## Purpose
This CMake file defines llvm-libc's proxy-header registration helper and registers macro and overlay header libraries.

## Important APIs/Data Structures
Important CMake entry points and targets include `math_macros`, `math_function_macros`, `errno_macros`, `fcntl_macros`, `fenv_macros`, `netinet_in_macros`, `pthread_macros`, `sched_macros`, `signal_macros`, `stdlib_macros`, `stdio_macros`, `sys_epoll_macros`.

## Control Flow
It defines `add_proxy_header_library`, conditionally appends `FULL_BUILD_DEPENDS`, then registers macro proxies and overlay headers for C/POSIX domains such as math, errno, fcntl, stdio, stdlib, unistd, time, sockets, and signals.

## Dependencies
Referenced llvm-libc dependency targets include `libc.include.elf`, `libc.include.errno`, `libc.include.fcntl`, `libc.include.fenv`, `libc.include.float`, `libc.include.limits`, `libc.include.link`, `libc.include.llvm-libc-macros.elf_macros`, `libc.include.llvm-libc-macros.error_number_macros`, `libc.include.llvm-libc-macros.fcntl_macros`, `libc.include.llvm-libc-macros.fenv_macros`, `libc.include.llvm-libc-macros.file_seek_macros`.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
Full-build and overlay-mode dependencies intentionally differ, so changes must preserve both paths. Platform conditionals such as `WIN32` time macros affect generated dependency closure.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
