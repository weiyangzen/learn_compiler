# Research: sources/linux/tools/testing/selftests/x86/lam.c

## Purpose
This 64-bit x86 selftest validates Linear Address Masking (LAM) behavior across user memory access, mmap ranges, syscalls, io_uring, fork/exec/thread inheritance, and PASID/SVA interactions.

## Important APIs/Data Structures
It defines LAM modes and masks (`LAM_NONE`, `LAM_U57_BITS`, `LAM_U57_MASK`), `arch_prctl` commands for tagged-address control, test-category bits, `struct testcases`, `struct file_io`, and io_uring queue/ring structures. Test arrays group malloc, max-bits, syscall, mmap, io_uring, inheritance, and PASID cases.

## Control Flow
`main()` skips if LAM is unavailable, parses `-t` test masks, supports a special `tests == 0` execve child mode, then runs selected test arrays through `run_test()`. Handlers enable tagged addresses, add metadata bits to pointers, exercise the target subsystem, and compare actual results with expected pass/fail behavior.

## Dependencies
It depends on x86_64 LAM kernel support, `arch_prctl`, signal recovery, mmap, io_uring syscalls, fork/exec/clone behavior, and optional DSA/PASID sysfs paths for PASID tests.

## Integration Points
The x86 Makefile builds it as `lam_64`. It uses kselftest output helpers and may recursively exec itself for inheritance checks.

## Risks
The test spans many kernel subsystems, so failures can come from LAM, io_uring availability, address-space layout, DSA/PASID configuration, or privilege/sysfs limitations. It uses hard-coded low/high address assumptions.

## Test/Build Signals
`KSFT_SKIP` is returned when LAM is unavailable. `ksft_set_plan()` and `ksft_exit_pass()` report results after running selected cases; individual handlers print diagnostic messages.
