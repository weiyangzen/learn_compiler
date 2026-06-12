# Research: sources/linux/arch/hexagon/kernel/module.c

## Purpose
This file implements Hexagon-specific ELF module relocation handling. It adapts the generic Linux module loader to the relocation types and patching rules emitted for Hexagon objects.

## Important APIs/Data Structures
The top-level interfaces are `module_frob_arch_sections()` and `apply_relocate_add()`. The relocation switch in `apply_relocate_add()` handles Hexagon relocation types such as `R_HEXAGON_HI16`, `R_HEXAGON_LO16`, `R_HEXAGON_32`, `R_HEXAGON_32_PCREL`, `R_HEXAGON_PLT_B22_PCREL`, and the `R_HEXAGON_GOTOFF_*` variants.

## Control Flow
During module load, the generic loader invokes the architecture hooks with ELF section headers and relocation records. `apply_relocate_add()` iterates relocation entries, decodes the relocation type, computes the relocated value, patches the target location, and rejects unknown relocations through the default path.

## Dependencies
The file depends on ELF type definitions, module-loader interfaces, and architecture relocation constants from `<asm/module.h>`. It also relies on the module core to provide section metadata and mapped load addresses.

## Integration Points
`kernel/Makefile` compiles this file only when `CONFIG_MODULES` is enabled, and the module loader reaches it whenever a Hexagon module contains relocation sections. Its output must remain compatible with symbols exported by `hexagon_ksyms.c` and other linked architecture objects.

## Risks
Relocation bugs are severe because they can produce modules that load but execute incorrect addresses later. The architecture-specific relocation switch is also a maintenance hotspot when toolchains add or change emitted relocation patterns.

## Test/Build Signals
Compile and link coverage exists only in module-enabled builds. Functional signals come from successfully loading modules that exercise each supported relocation class and from rejecting unsupported relocation records cleanly.
