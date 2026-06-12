# Research: sources/linux/include/asm-generic/access_ok.h

## Purpose
Provides a generic implementation of `access_ok()` for validating whether a user pointer range lies within the task user-address limit.

## Important APIs/Data Structures
Defines `TASK_SIZE_MAX` fallback, `__access_ok(const void __user *ptr, unsigned long size)`, and `access_ok(addr, size)` when an architecture has not supplied its own versions.

## Control Flow
The helper converts the pointer to an unsigned long, checks for overflow by ensuring `size <= limit` and `addr <= limit - size`, and wraps the result in `likely()` for `access_ok()`.

## Dependencies
Requires architecture/user-address macros such as `TASK_SIZE`, `__user`, and compiler branch prediction helpers from the include environment.

## Integration Points
Used by generic uaccess paths before copying data between kernel and user memory on architectures that adopt the generic check.

## Risks
The check is only a range validation, not a fault-proof access. Wrong `TASK_SIZE` or pointer-width assumptions can create security bugs. Zero-size and overflow cases must remain correct.

## Test/Build Signals
Build signal is successful uaccess compilation on generic architectures. Runtime signals include correct rejection of kernel/out-of-range user pointers and no regressions in user-copy tests.
