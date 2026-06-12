# Research: sources/linux/arch/powerpc/boot/opal-calls.S

## Purpose
Assembly stubs for entering the OPAL firmware call interface. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `opal_kentry`, `name`, `opal_call`, `opal_return`; macros/constants such as `OPAL_CALL`. The include list shows direct coupling to `ppc_asm.h`, `../include/asm/opal-api.h`.

## Control Flow
Execution is encoded directly in assembly labels such as `opal_kentry`, `name`, `opal_call`, `opal_return`. Control passes through those labels with no C runtime available yet, so register setup, firmware calls, cache handling, or arithmetic happens exactly in the order written.

## Dependencies
Direct source dependencies include `ppc_asm.h`, `../include/asm/opal-api.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
It integrates into the bootwrapper either as a board/platform hook, as startup assembly reached by the linked image header, or as a support routine used by `main.c` and related platform glue.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
