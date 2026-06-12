# Research: sources/linux/arch/arm64/include/asm/dmi.h

## Purpose
Supplies arm64 DMI/SMBIOS mapping helpers built on cached `ioremap()` mappings and kernel allocation primitives.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_DMI_H`, `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`, `dmi_alloc`.

## Control Flow
The logic is declarative macros: map firmware tables with `ioremap_cache()`, unmap with `iounmap()`, and allocate buffers with `kzalloc()`.

## Dependencies
- Direct header dependencies: `<linux/io.h>`, `<linux/slab.h>`.

## Integration Points
Used by generic DMI scanning code when parsing firmware tables on arm64 systems.

## Risks
Mapping firmware memory with the wrong attributes would make early table parsing unreliable or slow.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
