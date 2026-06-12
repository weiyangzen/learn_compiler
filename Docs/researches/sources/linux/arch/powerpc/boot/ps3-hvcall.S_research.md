# Research: sources/linux/arch/powerpc/boot/ps3-hvcall.S

## Purpose
Assembly wrappers for PlayStation 3 hypervisor calls used during boot. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
The file is mostly declarative, so its important surface is the literal layout, directives, or generated text it contributes rather than a large named API set. The include list shows direct coupling to `ppc_asm.h`.

## Control Flow
Execution is encoded directly in assembly labels such as its exported labels. Control passes through those labels with no C runtime available yet, so register setup, firmware calls, cache handling, or arithmetic happens exactly in the order written.

## Dependencies
Direct source dependencies include `ppc_asm.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
It integrates into the bootwrapper either as a board/platform hook, as startup assembly reached by the linked image header, or as a support routine used by `main.c` and related platform glue.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
