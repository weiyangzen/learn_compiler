# Research: sources/linux/arch/x86/purgatory/entry64.S

## Purpose
This assembly file is the final 64-bit jump stub from purgatory into the new kernel, restoring a flat GDT, data segments, stack, general registers, and jump target.

## Important APIs/Data Structures
- `entry64` is the executable entry symbol.
- `entry64_regs` stores the register image, including the final RIP.
- Embedded GDT and stack storage provide a minimal runtime environment independent of the old kernel.

## Control Flow
- The code loads its GDT, sets all data segments to a flat descriptor, switches to a dedicated stack, performs an `lretq` into the desired code segment, reloads all general registers from `entry64_regs`, and jumps to the stored RIP.

## Dependencies
- Depends on the purgatory image prepopulating `entry64_regs` and `stack` content appropriately.

## Integration Points
- Used by `setup-x86_64.S` after the C purgatory verification step passes.

## Risks
- Register restoration and segment assumptions must match the expectations of the target kernel entry.
- This stub has no error recovery path.

## Test/Build Signals
- Built into the standalone purgatory image.
