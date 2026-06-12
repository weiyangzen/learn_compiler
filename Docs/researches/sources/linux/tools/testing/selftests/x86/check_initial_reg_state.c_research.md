# Research: sources/linux/tools/testing/selftests/x86/check_initial_reg_state.c

## Purpose
This test verifies the initial general-purpose register and flags state observed immediately at process entry after `execve()`.

## Important APIs/Data Structures
Global variables store register snapshots captured by an inline assembly `real_start` entry point before jumping to `_start`. It checks `ax/bx/cx/dx/si/di/bp/sp/flags` and, on x86_64, `r8` through `r15`.

## Control Flow
The custom entry code saves registers and flags, then transfers to the normal C runtime. `main()` verifies that all GPRs except the stack pointer are zero and that flags equal `0x202`.

## Dependencies
It depends on custom linker entry support and static linking flags supplied by the x86 Makefile. Architecture-specific inline assembly handles 32-bit and 64-bit register names.

## Integration Points
The Makefile builds this target with `-Wl,-ereal_start -static` for both 32-bit and 64-bit variants.

## Risks
The test is sensitive to linker behavior and C runtime startup. If built without the special entry point, it reports that the test was built incorrectly.

## Test/Build Signals
Runtime prints `[OK]` or `[FAIL]` for GPR and FLAGS checks. Nonzero exit indicates at least one mismatch.
