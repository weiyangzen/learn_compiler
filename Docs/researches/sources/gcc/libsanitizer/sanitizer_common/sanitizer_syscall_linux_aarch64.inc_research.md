# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_aarch64.inc

## Purpose
This include file implements raw Linux syscalls for AArch64 without going through libc. Sanitizer runtimes use it when they need low-level syscalls that avoid allocator, interceptor, or errno side effects.

## Important APIs/Data Structures
- `SYSCALL(name)`: maps symbolic syscall names to `__NR_name`.
- Overloaded `__internal_syscall(...)` functions for 0 through 6 arguments.
- Variadic macro dispatch helpers `__SYSCALL_NARGS`, `__SYSCALL_CONCAT`, and `__SYSCALL_DISP`.
- `internal_syscall(...)`: public macro façade over the overload set.
- `internal_iserror(...)`: decodes kernel-style negative errno returns.

## Control Flow
- Each overload places the syscall number in register `x8`, arguments in `x0` through `x5`, issues `svc 0`, and returns the value from `x0`.
- The macro dispatcher counts variadic arguments and selects the right overload wrapper automatically.
- `internal_iserror` treats return values in the Linux raw-syscall error range `[-4095, -1]` as failures and writes the negated code into the caller-provided errno slot.

## Dependencies
- Requires AArch64 register naming and inline-assembly support from the compiler.
- Depends on sanitizer integer typedefs such as `u64`, `uptr`, and platform syscall numbers.

## Integration Points
- Included by sanitizer low-level runtime code that must invoke Linux syscalls before libc or interceptors are safe to use.
- Shares the same conceptual interface as the other architecture-specific syscall include files.

## Risks
- ABI mistakes in register assignment or clobbering would corrupt all low-level syscalls on this platform.
- The raw return convention differs from libc; callers must use `internal_iserror` rather than `errno` directly.

## Test/Build Signals
- The fixed register assignments and `svc 0` instruction are the core architecture-specific build signal.
- Similar structure across architectures suggests this file is validated mostly by cross-platform sanitizer bring-up and smoke tests.
