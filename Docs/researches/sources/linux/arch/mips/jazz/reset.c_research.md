# Research: sources/linux/arch/mips/jazz/reset.c

## Purpose
Implements machine restart for Jazz hardware by driving the keyboard controller directly instead of relying on firmware reset services.

## Important APIs/Data Structures
Important routines are `jazz_write_output`, `jazz_write_command`, `jazz_read_status`, `kb_wait`, and `jazz_machine_restart`.

## Control Flow
The helpers busy-wait for keyboard-controller readiness, then `jazz_machine_restart` loops forever issuing command `0xd1` followed by output `0x00`, the sequence expected to trigger a hardware reset.

## Dependencies
Depends on `asm/jazz.h` keyboard-controller mappings, `linux/jiffies.h` timing helpers, and setup code that assigns `_machine_restart` to this implementation.

## Integration Points
Integrated through `_machine_restart` in Jazz setup code and ultimately invoked by generic reboot paths when the kernel requests a restart on Jazz systems.

## Risks
This path assumes the classic controller behavior and never returns. If the controller interface is absent or wedged, restart degenerates into an infinite busy loop.

## Test/Build Signals
Build signal is simple linkage into the Jazz platform. Runtime confidence comes from successful warm resets on hardware or emulation; there are no local self-tests.
