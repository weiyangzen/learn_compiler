# Research: sources/linux/arch/arm/kernel/swp_emulate.c

## Purpose
This file emulates deprecated ARM `SWP`/`SWPB` instructions using exclusive load/store sequences when hardware support is absent or disabled.

## Important APIs/data structures
- Undefined-instruction handler `swp_handler()`.
- Emulation core `emulate_swpX()`.
- Fault helper `set_segfault()`.
- Procfs status hook `proc_status_show()`.
- Undef hook descriptor `swp_hook`.
- Counters: `swpcounter`, `swpbcounter`, `abtcounter`, `previous_pid`.

## Control flow
The late init path registers `/proc/cpu/swp_emulation` and an undefined-instruction hook for ARM user-mode SWP/SWPB encodings on ARMv7+ CPUs.

When the hook fires, `swp_handler()` first records a perf software emulation event, uses `arm_check_condition()` to reject non-executing conditional instructions, logs the calling process the first time it sees a new PID, decodes source/destination/address registers from the trapped instruction, checks userspace access, and calls `emulate_swpX()`.

`emulate_swpX()` uses inline `ldrex/strex` or `ldrexb/strexb` loops under temporary uaccess enablement, retrying on `-EAGAIN` until success or pending signal. Success updates the emulation counters and writes the loaded value back into the destination register. Faults are converted into a user `SIGSEGV` via `set_segfault()`.

## Dependencies
- Undefined-instruction hook infrastructure from `traps.c`.
- ARM opcode condition helper from `opcodes.c`.
- Perf software event reporting.
- User access and mm/vma inspection helpers.

## Integration points
- Active only for user-mode ARM-state SWP/SWPB instructions.
- Provides observability via procfs and perf emulation-fault counters.

## Risks
- Instruction emulation must preserve precise architectural behavior, including condition codes, alignment rules, and fault semantics.
- Heavy reliance on inline assembly exception tables makes this path maintenance-sensitive.

## Test/build signals
- Config gates include `CONFIG_PROC_FS`.
- Runtime signals are successful execution of legacy binaries using SWP/SWPB, `/proc/cpu/swp_emulation` counters, and the log line `Registering SWP/SWPB emulation handler`.
