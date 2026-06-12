# Research: sources/linux/arch/powerpc/boot/ops.h

## Purpose
Central bootwrapper contract header for platform, device-tree, console, and loader operation tables. It sits in the pre-kernel PowerPC bootwrapper, so its job is to make firmware state, image layout, or board-specific setup usable before control transfers into the real kernel. As a header, it primarily defines compile-time contracts rather than standalone runtime behavior.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `getprop`, `setprop`, `setprop_str`, `del_node`, `__dt_fixup_mac_addresses`, `free`, `exit`, `__attribute__`; data structures such as `platform_ops`, `dt_ops`, `console_ops`, `serial_console_data`, `loader_info`; macros/constants such as `_PPC_BOOT_OPS_H_`, `BOOT_COMMAND_LINE_SIZE`, `MAX_PATH_LEN`, `MAX_PROP_LEN`, `setprop_val`, `dt_fixup_mac_addresses`. The include list shows direct coupling to `stddef.h`, `types.h`, `string.h`.

## Control Flow
There is no independent runtime path here; consumers include the header and then use its declarations, inline helpers, constants, or structure layouts to drive early boot or crypto code elsewhere.

## Dependencies
Direct source dependencies include `stddef.h`, `types.h`, `string.h`. Boot-side dependencies are especially sensitive because these files run before the full kernel services, allocator, and driver model are available.

## Integration Points
Other bootwrapper translation units include this header to agree on register layout, operation tables, ELF metadata, libc-like helper prototypes, or board-specific constants while they share one early-boot binary.

## Risks
This code runs very early, often before robust diagnostics or recovery paths exist, so malformed firmware data, bad addresses, or incorrect cache/register sequencing can fail as silent hangs, corrupted images, or unbootable systems. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC boot objects is the first signal that the local contracts are consistent. Runtime signals are early boot console messages, successful DT fixups, image decompression, or reaching kernel entry on the intended board or firmware environment.
