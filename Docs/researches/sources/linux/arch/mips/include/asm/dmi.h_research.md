# Research: sources/linux/arch/mips/include/asm/dmi.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The macro surface is anchored by `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`, `dmi_alloc`, `SMBIOS_ENTRY_POINT_SCAN_START`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`, `dmi_alloc`, `SMBIOS_ENTRY_POINT_SCAN_START`.

## Dependencies
Direct dependencies are `linux/io.h`, `linux/memblock.h`. Compile-time variation is controlled by `CONFIG_MACH_LOONGSON64`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 20 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
