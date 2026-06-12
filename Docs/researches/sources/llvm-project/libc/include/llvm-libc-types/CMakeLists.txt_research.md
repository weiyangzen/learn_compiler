# Research: sources/llvm-project/libc/include/llvm-libc-types/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/CMakeLists.txt` is the top-level type-header registry for LLVM libc's generated include tree.

## Important APIs and Data Structures

The important build APIs are the registered header targets `off64_t`, `size_t`, `rsize_t`, `ssize_t`, `__atfork_callback_t`, `__search_compare_t`, `__call_once_func_t`, `__dl_iterate_phdr_callback_t`, `__exec_argv_t`, `__exec_envp_t`, `__futex_word`, `pid_t`, `__mutex_type`, `__barrier_type`, `__pthread_once_func_t`, `__pthread_start_t`, `__pthread_tss_dtor_t`, `__qsortcompare_t`, `__qsortrcompare_t`, `__thread_type`, `blkcnt_t`, `blksize_t`, and 216 more. The source headers named in the registration include `off64_t.h`, `size_t.h`, `rsize_t.h`, `ssize_t.h`, `__atfork_callback_t.h`, `__search_compare_t.h`, `__call_once_func_t.h`, `__dl_iterate_phdr_callback_t.h`, `__exec_argv_t.h`, `__exec_envp_t.h`, `__futex_word.h`, `pid_t.h`, `__mutex_type.h`, `__barrier_type.h`, `__pthread_once_func_t.h`, `__pthread_start_t.h`, and 223 more.

## Control Flow

CMake registers scalar, structure, ELF, and UEFI type headers with explicit dependencies and chooses architecture/time-width variants where configuration requires it.

## Dependencies

Dependencies are expressed through `DEPENDS` lists such as `.size_t`, `.__futex_word`, `.pid_t`, `.off64_t`, `.ssize_t`, `libc.include.llvm-libc-macros.annex_k_macros`, `.errno_t`, `libc.include.llvm-libc-macros.sys_select_macros`, `libc.include.llvm-libc-macros.stdint_macros`, `.in_addr_t`, `.__mutex_type`, `.clockid_t`, `.__barrier_type`, `.__thread_type`, `.ino_t`, `.off_t`, `libc.include.llvm-libc-macros.link_macros`, `.key_t`, and 47 more and through build variables like `LIBC_TARGET_OS`, `LIBC_TARGET_ARCHITECTURE`, and `LIBC_TYPES_TIME_T_IS_32_BIT` when present.

## Integration Points

These targets are consumed by HdrGen and by other include targets using CMake target names such as `libc.include.llvm-libc-macros.*` or local `.type` dependencies.

## Risks

Incorrect target names or missing dependency edges can make generated headers compile only in lucky include orders. Platform-specific replacements are especially sensitive because the top-level registry changes behavior when an OS-specific target exists.

## Test/Build Signals

Build signals are CMake configuration completing with the expected header targets and downstream generated headers depending on the correct macro/type targets. Test signals include clean incremental rebuilds after changing a registered header and successful multi-target configuration.
