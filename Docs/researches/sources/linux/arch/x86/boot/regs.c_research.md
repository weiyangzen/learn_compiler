# Research: sources/linux/arch/x86/boot/regs.c

## Purpose
Initializes BIOS register frames in a consistent, conservative way before setup code issues firmware interrupts.

## Important APIs/Data Structures
- `initregs` zeroes a `struct biosregs`, pre-sets `EFLAGS_CF`, and seeds the segment registers from the current execution context.

## Control Flow
Firmware callers allocate a `struct biosregs`, pass it to `initregs`, then fill only the fields needed for a particular BIOS service. The carry flag starts set so code can detect BIOS calls that leave the output frame untouched rather than explicitly clearing or setting CF.

## Dependencies
Depends on `boot.h`, local `memset`, and inline helpers that read the current DS/ES/FS/GS values.

## Integration Points
Almost every BIOS-interrupt caller in the setup tree uses this helper before invoking `intcall`. It centralizes the register-frame baseline so each caller does not have to duplicate the same setup.

## Risks
The helper assumes segment registers should default to the current setup segments; callers that need a different segment must override fields afterwards. Its conservative CF preset also only helps if BIOS callers actually inspect the returned flags.

## Test/Build Signals
Build signal is trivial linkage into setup objects. Runtime signal is more reliable BIOS calling behavior across memory, video, keyboard, and disk query paths.
