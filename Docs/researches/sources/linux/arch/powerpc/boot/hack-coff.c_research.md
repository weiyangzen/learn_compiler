# Research: sources/linux/arch/powerpc/boot/hack-coff.c

## Purpose
Post-processing helper that adjusts COFF image metadata for PowerPC boot images. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `main`; data structures such as `external_filehdr`, `external_scnhdr`; macros/constants such as `AOUT_MAGIC`, `get_16be`, `put_16be`, `get_32be`. The include list shows direct coupling to `stdio.h`, `stdlib.h`, `unistd.h`, `fcntl.h`, `string.h`, `rs6000.h`.

## Control Flow
The implementation is organized around `main`. Helper routines prepare local state first, then the externally visible entry points parse firmware handoff data, rewrite device-tree or board state, move image buffers, or initialize an early console before control moves deeper into the bootwrapper.

## Dependencies
Direct source dependencies include `stdio.h`, `stdlib.h`, `unistd.h`, `fcntl.h`, `string.h`, `rs6000.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
It integrates into the bootwrapper either as a board/platform hook, as startup assembly reached by the linked image header, or as a support routine used by `main.c` and related platform glue.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment. The presence of clear public helpers such as `main` also indicates what should appear in stack traces or symbol maps when this code is present.
