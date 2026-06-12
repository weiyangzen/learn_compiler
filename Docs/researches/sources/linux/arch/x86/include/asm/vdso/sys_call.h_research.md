# Research: sources/linux/arch/x86/include/asm/vdso/sys_call.h

## Purpose
This header provides the inline syscall macro layer used by x86 vDSO code to fall back into the kernel when a fast userspace implementation is unavailable or invalid.

## Important APIs/data structures
- Architecture-selection macros define the instruction sequence, register assignment, syscall-number mapping, and clobber list for x86-64 versus x86-32.
- `_VDSO_SYSCALL(name, suf32, ...)` is the common assembly wrapper.
- `VDSO_SYSCALL0` through `VDSO_SYSCALL5` are typed convenience macros that bind arguments to the correct fixed registers and invoke `_VDSO_SYSCALL`.
- On 32-bit builds, `__sys_instr` uses `ALTERNATIVE(...)` to patch between `int $0x80` and `call __kernel_vsyscall` depending on `X86_FEATURE_SYSFAST32`.

## Control flow
Callers expand one of the `VDSO_SYSCALL*` macros, which initializes local register variables, loads the syscall number into `%eax`/`%rax`, executes the configured trap instruction, and returns the raw result. The control flow diverges by architecture: x86-64 always uses `syscall`, while 32-bit chooses an instruction sequence through the alternatives framework.

## Dependencies
- Includes compiler helpers, x86 CPU feature definitions, and the alternatives-patching API.
- Depends on syscall-number macros `__NR_*` and on the 32-bit `__kernel_vsyscall` trampoline being available when relevant.
- Requires GCC/Clang support for named register variables and inline asm.

## Integration points
- The time fallback helpers in neighboring vDSO headers use these macros directly.
- Any x86 vDSO path needing a kernel fallback can use this interface without introducing an out-of-line wrapper.
- 32-bit fast-system-call optimization integrates with the alternatives subsystem and CPU feature discovery.

## Risks
- ABI errors here would affect every vDSO syscall fallback at once, making this header a high-leverage failure point.
- The header intentionally omits `VDSO_SYSCALL6` because `%ebp` handling is problematic with frame pointers on 32-bit; attempts to extend it casually would be risky.
- Callers receive raw syscall return conventions, not libc-style `errno` handling.

## Test/build signals
- Build signal: all users of `VDSO_SYSCALL*` must compile with correct register constraints on both 32-bit and 64-bit x86.
- Runtime signal: fallback paths such as `clock_gettime` and `gettimeofday` should return the same results as direct syscalls.
- CPU-feature signal: on 32-bit systems, the alternatives framework should patch in the faster `__kernel_vsyscall` path when supported.
