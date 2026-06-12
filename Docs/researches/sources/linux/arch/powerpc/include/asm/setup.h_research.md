# Research: sources/linux/arch/powerpc/include/asm/setup.h

## Purpose
Architecture setup declarations for early boot, relocation, initrd discovery, mitigation fixups, and firmware-specific exception modes. The header comment frames it as Used in very early kernel initialization These are bit flags.

## Important APIs/Data Structures
Key callable entry points include `ppc_printk_progress`, `reloc_offset`, `add_reloc_offset`, `reloc_got2`, `check_for_initrd`, `mem_topology_setup`, `initmem_init`, `setup_panic`. Important data structures or enums include `device_node`, `l1d_flush_type`. Important compile-time constants/macros include `_ASM_POWERPC_SETUP_H`, `PTRRELOC`, `ARCH_PANIC_TIMEOUT`. Its direct include surface ties it to `uapi/asm/setup.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `ppc_printk_progress`, `reloc_offset`, `add_reloc_offset`, `reloc_got2`, `check_for_initrd`, `mem_topology_setup`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `uapi/asm/setup.h`. Conditional compilation is visibly shaped by `CONFIG_NUMA`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_BARRIER_NOSPEC`, `CONFIG_PPC_E500`, `CONFIG_PPC32`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `ppc_printk_progress`, `reloc_offset`, `add_reloc_offset`, `reloc_got2`, `check_for_initrd`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_NUMA`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_BARRIER_NOSPEC`, `CONFIG_PPC_E500`, `CONFIG_PPC32`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `ppc_printk_progress`, `reloc_offset`, `add_reloc_offset`, `reloc_got2`.
