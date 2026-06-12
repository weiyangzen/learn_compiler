# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_loongarch64.inc

## Purpose
Implements raw Linux syscall dispatch for LoongArch64 sanitizer runtimes using the documented kernel ABI.

## Important APIs and Data Structures
Defines `SYSCALL(name)`, `INTERNAL_SYSCALL_CLOBBERS`, overloads `__internal_syscall` for zero through seven arguments, variadic argument-count dispatch for `internal_syscall(...)`, and `internal_iserror`.

## Control Flow
Each overload places the syscall number in `$a7`, arguments in `$a0` through `$a6`, executes `syscall 0`, and returns `$a0`. Clobber lists include memory and temporary registers `$t0` through `$t8`. `internal_iserror` maps Linux negative errno return values to positive internal errno values.

## Dependencies
The file depends on LoongArch64 register naming, GCC local register variables, Linux `__NR_*` constants, sanitizer integer typedefs, and compiler support for the clobber syntax.

## Integration Points
Shared sanitizer Linux code can include this file to get the standard `internal_syscall` interface on LoongArch64. Seven-argument support distinguishes it from some older architecture shims and may be needed by ABI-specific calls.

## Risks
The explicit clobber list must track the kernel ABI; missing clobbers can produce subtle miscompilations. Cast choices mix `u64` and `long`, so sign extension must be correct for each syscall argument. The argument-count macro must continue to align with the available overloads.

## Test and Build Signals
LoongArch64 compiler-rt builds validate assembly syntax and register names. Runtime signals include successful sanitizer initialization and OS operations on LoongArch64 Linux, plus failure-path tests for `internal_iserror`.
