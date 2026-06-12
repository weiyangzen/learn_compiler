# Research: sources/linux/arch/powerpc/boot/decompress.c

## Purpose
Wrapper around the kernel decompression helpers that lets the PowerPC bootwrapper partially or fully inflate the embedded kernel image. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `flush`, `print_err`, `partial_decompress`; macros/constants such as `STATIC`, `INIT`. The include list shows direct coupling to `elf.h`, `page.h`, `string.h`, `stdio.h`, `ops.h`, `reg.h`. Within the bootwrapper, the important contracts are the operation tables, firmware/device-tree handles, and image metadata passed across early-boot helper layers.

## Control Flow
The implementation is organized around `flush`, `print_err`, `partial_decompress`. Helper routines prepare local state first, then the externally visible entry points parse firmware handoff data, rewrite device-tree or board state, move image buffers, or initialize an early console before control moves deeper into the bootwrapper.

## Dependencies
Direct source dependencies include `elf.h`, `page.h`, `string.h`, `stdio.h`, `ops.h`, `reg.h`, `types.h`, `decompress_inflate.c`. Configuration gating visible in the file includes `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_XZ`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
The file integrates through shared bootwrapper operation tables such as `platform_ops`, `dt_ops`, or `console_ops`, which let platform-specific code plug into the generic startup path.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
Compilation is gated by `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_XZ`, which is the first signal that this path is active in a given build. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment. The presence of clear public helpers such as `flush`, `print_err`, `partial_decompress` also indicates what should appear in stack traces or symbol maps when this code is present.
