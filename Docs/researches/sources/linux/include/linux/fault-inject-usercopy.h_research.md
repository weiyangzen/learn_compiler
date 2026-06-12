# Research: sources/linux/include/linux/fault-inject-usercopy.h

## Purpose
This header exposes the usercopy fault-injection hook used to deliberately fail copy-to-user or copy-from-user paths.

## Important APIs/Data Structures
The only exported API is `bool should_fail_usercopy(void)`, which lets call sites ask whether a usercopy operation should fail.

## Control Flow
The control flow is external to this file: a caller checks `should_fail_usercopy()` before performing a usercopy and returns an error when the fault-injection policy says to fail.

## Dependencies
It includes `linux/types.h` for `bool`.

## Integration Points
The header integrates with hardened or generic usercopy code and the broader fault-injection subsystem.

## Risks
Incorrect call placement can inject failures after partial copies or miss failure paths that tests expect to exercise.

## Test/Build Signals
Build coverage comes from usercopy code including the hook. Runtime signals are fault-injection tests that enable usercopy failure and verify expected `-EFAULT` behavior.
