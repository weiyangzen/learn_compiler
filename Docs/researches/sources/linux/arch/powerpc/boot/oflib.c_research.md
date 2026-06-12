# Research: sources/linux/arch/powerpc/boot/oflib.c

## Purpose
Low-level Open Firmware client-interface helpers and wrappers. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `of_init`, `of_call_prom`, `of_call_prom_ret`, `string_match`, `check_of_version`, `of_claim`, `of_exit`, `of_getprop`; data structures such as `prom_args`; macros/constants such as `ADDR`. The include list shows direct coupling to `stddef.h`, `types.h`, `elf.h`, `string.h`, `stdio.h`, `page.h`. Within the bootwrapper, the important contracts are the operation tables, firmware/device-tree handles, and image metadata passed across early-boot helper layers.

## Control Flow
The implementation is organized around `of_init`, `of_call_prom`, `of_call_prom_ret`, `string_match`, `check_of_version`, `of_claim`. Helper routines prepare local state first, then the externally visible entry points parse firmware handoff data, rewrite device-tree or board state, move image buffers, or initialize an early console before control moves deeper into the bootwrapper.

## Dependencies
Direct source dependencies include `stddef.h`, `types.h`, `elf.h`, `string.h`, `stdio.h`, `page.h`, `ops.h`, `of.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
The file integrates through shared bootwrapper operation tables such as `platform_ops`, `dt_ops`, or `console_ops`, which let platform-specific code plug into the generic startup path.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment. The presence of clear public helpers such as `of_init`, `of_call_prom`, `of_call_prom_ret`, `string_match` also indicates what should appear in stack traces or symbol maps when this code is present.
