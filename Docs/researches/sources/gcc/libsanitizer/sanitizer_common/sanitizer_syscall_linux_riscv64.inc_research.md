# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_riscv64.inc

## Purpose
This include file implements raw Linux syscall wrappers for RISC-V 64-bit targets.

## Important APIs/Data Structures
- `SYSCALL(name)` macro to `__NR_name`.
- `INTERNAL_SYSCALL_CLOBBERS`, limited here to `"memory"`.
- `__internal_syscall(...)` overloads for 0 through 7 arguments.
- Variadic macro dispatcher defining `internal_syscall(...)`.
- `internal_iserror(...)` for raw Linux error decoding.

## Control Flow
- The syscall number is loaded into `a7`, arguments into `a0` through `a6`, and `ecall` performs the trap.
- Return values are read from `a0`.
- The dispatcher macros choose the appropriate overload at preprocessing time based on argument count.
- `internal_iserror` maps raw negative returns to positive errno outputs.

## Dependencies
- RISC-V local register variable support and inline assembly.
- Linux syscall constants and sanitizer core integer types.

## Integration Points
- Used by the sanitizer runtime in low-level contexts where invoking libc wrappers would be unsafe or incorrect.
- Matches the same public interface as the other Linux architecture-specific syscall files.

## Risks
- The comment block makes clear that ABI documentation was pieced together from kernel sources and external references, so long-term maintenance depends on keeping those assumptions aligned with real toolchain behavior.
- A mismatched calling convention would affect every runtime syscall on this platform.

## Test/Build Signals
- The explicit architecture commentary and `ecall` sequence are strong bring-up signals.
- Runtime validation is likely integration-heavy because the wrapper logic is simple but deeply platform dependent.
