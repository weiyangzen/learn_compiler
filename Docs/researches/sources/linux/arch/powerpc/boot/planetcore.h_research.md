# Research: sources/linux/arch/powerpc/boot/planetcore.h

## Purpose
PlanetCore key names and helper declarations shared by board support files. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel. As a header, it primarily defines compile-time contracts rather than standalone runtime behavior.

## Important APIs/Data Structures
Important surfaced elements are macros/constants such as `_PPC_BOOT_PLANETCORE_H_`, `PLANETCORE_KEY_BOARD_TYPE`, `PLANETCORE_KEY_BOARD_REV`, `PLANETCORE_KEY_MB_RAM`, `PLANETCORE_KEY_MAC_ADDR`, `PLANETCORE_KEY_FLASH_SPEED`. The include list shows direct coupling to `types.h`.

## Control Flow
There is no independent runtime path here; consumers include the header and then use its declarations, inline helpers, constants, or structure layouts to drive early boot or crypto code elsewhere.

## Dependencies
Direct source dependencies include `types.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
Other bootwrapper translation units include this header to agree on register layout, operation tables, ELF metadata, libc-like helper prototypes, or board-specific constants while they share one early-boot binary.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
