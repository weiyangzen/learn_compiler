# Research: sources/linux/arch/powerpc/boot/libfdt-wrapper.c

## Purpose
Adapter layer that exposes libfdt services through the bootwrapper's device-tree operation table. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `expand_buf`, `fdt_wrapper_getprop`, `fdt_wrapper_setprop`, `fdt_wrapper_del_node`, `fdt_wrapper_finalize`, `fdt_init`; macros/constants such as `DEBUG`, `BAD_ERROR`, `check_err`, `offset_devp`, `devp_offset_find`, `devp_offset`. The include list shows direct coupling to `stddef.h`, `stdio.h`, `page.h`, `libfdt.h`, `ops.h`. Within the bootwrapper, the important contracts are the operation tables, firmware/device-tree handles, and image metadata passed across early-boot helper layers.

## Control Flow
The implementation is organized around `expand_buf`, `fdt_wrapper_getprop`, `fdt_wrapper_setprop`, `fdt_wrapper_del_node`, `fdt_wrapper_finalize`, `fdt_init`. Helper routines prepare local state first, then the externally visible entry points parse firmware handoff data, rewrite device-tree or board state, move image buffers, or initialize an early console before control moves deeper into the bootwrapper.

## Dependencies
Direct source dependencies include `stddef.h`, `stdio.h`, `page.h`, `libfdt.h`, `ops.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
The file integrates through shared bootwrapper operation tables such as `platform_ops`, `dt_ops`, or `console_ops`, which let platform-specific code plug into the generic startup path.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment. The presence of clear public helpers such as `expand_buf`, `fdt_wrapper_getprop`, `fdt_wrapper_setprop`, `fdt_wrapper_del_node` also indicates what should appear in stack traces or symbol maps when this code is present.
