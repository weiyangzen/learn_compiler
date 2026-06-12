# Research: sources/linux/arch/powerpc/boot/zImage.lds.S

## Purpose
Primary linker script for the PowerPC zImage bootwrapper binary. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
The file is mostly declarative, so its important surface is the literal layout, directives, or generated text it contributes rather than a large named API set. The include list shows direct coupling to `asm-generic/vmlinux.lds.h`.

## Control Flow
Link-time control follows its output section declarations: the script orders image headers, text, data, embedded blobs, and trailer symbols so the bootwrapper binary lands at the addresses expected by firmware and startup assembly.

## Dependencies
Direct source dependencies include `asm-generic/vmlinux.lds.h`. Configuration gating visible in the file includes `CONFIG_PPC64_BOOT_WRAPPER`.

## Integration Points
It integrates into the bootwrapper either as a board/platform hook, as startup assembly reached by the linked image header, or as a support routine used by `main.c` and related platform glue.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
The strongest build signal is whether the generated intermediate or final image is produced without tool errors and with the expected embedded sections or assembly output. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
