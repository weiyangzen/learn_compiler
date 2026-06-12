# Research: sources/linux/arch/x86/include/asm/uaccess.h

## Purpose
Implements the x86 architecture layer for scalar user-memory access, unsafe user-access regions, nofault kernel reads/writes through user-access primitives, and atomic compare-exchange against user memory. It is the main glue between generic usercopy APIs and x86 SMAP, exception-table, and inline-assembly mechanisms.

## Important APIs/Data Structures
The key public macros are `get_user()`, `__get_user()`, `put_user()`, `__put_user()`, `user_access_begin()`, `user_access_end()`, `user_access_save()`, `user_access_restore()`, `arch_unsafe_get_user()`, `arch_unsafe_put_user()`, `unsafe_try_cmpxchg_user()`, `__try_cmpxchg_user()`, `unsafe_copy_to_user()`, `arch_get_kernel_nofault()`, and `arch_put_kernel_nofault()`. Important helpers include the SMAP toggles `__uaccess_begin()`, `__uaccess_end()`, `__uaccess_begin_nospec()`, the size-dispatch macros `__get_user_size()` and `__put_user_size()`, and the external asm entry points `__get_user_*`, `__put_user_*`, `copy_from_user_nmi()`, `strncpy_from_user()`, and `strnlen_user()`.

## Control Flow
Normal scalar access follows a predictable path: `get_user()` / `put_user()` call `might_fault()`, validate pointer typing, dispatch on operand size, execute carefully constrained inline assembly or helper-call sequences, and rely on exception tables to convert faults into `-EFAULT`. Unsafe regions first require `access_ok()` through `user_access_begin()`, then temporarily enable SMAP access with a speculation barrier, perform one or more unsafe accesses or `cmpxchg`, and finally close the window with `user_access_end()`. Several branches depend on compiler feature probes such as `CONFIG_CC_HAS_ASM_GOTO_OUTPUT` and `CONFIG_CC_HAS_ASM_GOTO_TIED_OUTPUT`, changing how faults are routed to labels.

## Dependencies
The file depends on compiler/instrumentation helpers, KASAN checks, memory-management types, SMAP helpers, exception-table macros, TLB flush headers, and the architecture split headers `asm/uaccess_32.h` or `asm/uaccess_64.h`. It also assumes arch-defined asm helpers and calling conventions for the `__get_user_*` and `__put_user_*` entry points.

## Integration Points
This is the x86 backend for the kernel's generic usercopy and nofault-access layers. Syscall argument handling, ptrace, fault-tolerant probing, hardened usercopy, KASAN instrumentation, and code using unsafe access regions all integrate through these macros.

## Risks
This header is one of the highest-risk interface layers in the architecture: a wrong size dispatch, missing `access_ok()`, bad SMAP bracketing, or incorrect exception-table annotation turns a recoverable user fault into corruption or privilege-boundary breakage. The heavy compiler-conditional asm also means toolchain differences can change code generation and fault routing in subtle ways.

## Test/Build Signals
Build signals include the compiler feature configs, `CONFIG_X86_32`, and any symbols provided by the arch asm helpers. Runtime confidence comes from usercopy fault-injection behavior, KASAN/instrumentation compatibility, nofault probing, `cmpxchg` fault handling, and correct SMAP behavior during syscall and ptrace paths.
