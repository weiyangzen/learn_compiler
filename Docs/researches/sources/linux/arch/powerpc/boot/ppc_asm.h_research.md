# Research: sources/linux/arch/powerpc/boot/ppc_asm.h

## Purpose
Assembly support macros shared across the PowerPC bootwrapper's `.S` files. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel. As a header, it primarily defines compile-time contracts rather than standalone runtime behavior.

## Important APIs/Data Structures
Important surfaced elements are macros/constants such as `_PPC64_PPC_ASM_H`, `cr0`, `cr1`, `cr2`, `cr3`, `cr4`.

## Control Flow
There is no independent runtime path here; consumers include the header and then use its declarations, inline helpers, constants, or structure layouts to drive early boot or crypto code elsewhere.

## Dependencies
Configuration gating visible in the file includes `CONFIG_PPC_8xx`, `CONFIG_PPC64_BOOT_WRAPPER`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
Other bootwrapper translation units include this header to agree on register layout, operation tables, ELF metadata, libc-like helper prototypes, or board-specific constants while they share one early-boot binary.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
Compilation is gated by `CONFIG_PPC_8xx`, `CONFIG_PPC64_BOOT_WRAPPER`, which is the first signal that this path is active in a given build. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
