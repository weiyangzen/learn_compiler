# Research: sources/linux/tools/testing/selftests/x86/single_step_syscall.c

## Purpose
Checks single-step trap behavior across syscall entry paths, including whether EFLAGS.TF is preserved or cleared around fast and int80 syscalls.

## Important APIs/Data Structures
Defines `sigtrap()`, `print_and_longjmp()`, `check_result()`, `fast_syscall_no_tf()`, architecture macros for `REG_IP`, `WIDTH`, and `INT80_CLOBBERS`, and uses `setjmp`/`longjmp` for recovery.

## Control Flow
The program installs SIGTRAP handling, sets trap flag around selected syscall sequences, records register/IP outcomes, and compares each path with expected clobber and trap behavior. Failures are reported per scenario before summary exit.

## Dependencies
Uses x86 inline assembly, raw syscall numbers, signal/ucontext handling, timing headers, and libc syscall wrappers.

## Integration Points
Covers kernel syscall entry/exit interaction with debug flags and userspace single-step debuggers.

## Risks
Sensitive to CPU mode, syscall instruction availability, exact register clobbers, and how compilers schedule inline assembly around TF manipulation.

## Test/Build Signals
Passing output reports expected results for each syscall path; build needs x86 register constants and inline assembly support.
