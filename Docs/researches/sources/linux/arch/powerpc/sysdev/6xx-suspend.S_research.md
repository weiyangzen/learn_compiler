# Research: sources/linux/arch/powerpc/sysdev/6xx-suspend.S

## Purpose
Provides the low-level standby entry/exit routine for 6xx-style Book3S 32-bit CPUs that use HID0 power-management bits instead of reset-based wakeup.

## Important APIs/Data Structures
Exports `_GLOBAL(mpc6xx_enter_standby)`. It manipulates `SPRN_HID0`, `MSR_EE`, `MSR_POW`, and thread-local flags at `TI_LOCAL_FLAGS`, specifically `_TLF_SLEEPING`.

## Control Flow
The routine saves LR, clears DOZE/NAP, sets HID0 sleep, rewrites LR to a local return label, marks the current thread as sleeping, enables interrupts plus power-management in MSR, and then loops forever until wakeup resumes execution at `ret_from_standby`. The return path clears HID0 sleep and restores LR before returning.

## Dependencies
Depends on architecture assembly headers for SPR/MSR constants and thread-info offsets. It is only built when suspend support and `CONFIG_PPC_BOOK3S_32` are enabled.

## Integration Points
Called by higher-level PowerPC suspend code that needs a primitive to actually place the CPU in standby and resume without a full reset path.

## Risks
This code runs with almost no safety net; any mistake in HID0/MSR sequencing or thread-flag offsets can hang suspend/resume entirely. The infinite branch loop is intentional and assumes wakeup changes the execution path externally.

## Test/Build Signals
The `sysdev/Makefile` gates compilation under suspend for Book3S 32-bit. Runtime validation is successful entry into standby and return through `ret_from_standby` without losing control flow or leaving HID0 sleep set.
