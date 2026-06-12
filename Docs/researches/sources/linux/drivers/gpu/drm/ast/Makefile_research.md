# Research: sources/linux/drivers/gpu/drm/ast/Makefile

## Purpose
The AST Makefile builds the composite DRM driver from chip-generation, cursor, DDC, output, core, memory, mode, POST, VGA, SIL164, and VBIOS objects.

## Important APIs/Data Structures
- `ast-y` lists generation files from `ast_2000.o` through `ast_2600.o`.
- It includes shared objects such as `ast_cursor.o`, `ast_ddc.o`, `ast_dp501.o`, `ast_dp.o`, `ast_drv.o`, `ast_mm.o`, and `ast_mode.o`.
- `obj-$(CONFIG_DRM_AST) := ast.o` binds the composite object to Kconfig.

## Control Flow
There is no runtime flow. Object membership determines which symbols are available to the AST PCI driver.

## Dependencies
The list must include all chip-specific create/post functions referenced from `ast_drv.c` and all output init functions referenced by mode configuration.

## Integration Points
The final `ast` object contains probe, power management, memory mapping, mode setting, output connectors, firmware handling, and per-generation setup.

## Risks
Removing a generation or output object causes link failures or missing runtime support for matching hardware. Including POST/VBIOS support is necessary even though those files are not part of this work item.

## Test/Build Signals
Compile `CONFIG_DRM_AST=m` and inspect link results for unresolved AST symbols. Runtime smoke coverage should probe at least one AST PCI device or compile-test all objects.
