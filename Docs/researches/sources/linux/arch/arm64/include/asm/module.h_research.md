# Research: sources/linux/arch/arm64/include/asm/module.h

## Purpose
Defines the arm64 module-loader metadata for PLT veneers and ADRP workarounds, including the architecture-specific per-module state and helper prototypes used when relocations exceed branch or ADRP reach.

## Important APIs/Data Structures
Key items are `struct mod_plt_sec`, `struct mod_arch_specific`, `struct plt_entry`, `module_emit_plt_entry()`, `module_emit_veneer_for_adrp()`, `is_forbidden_offset_for_adrp()`, `get_plt_entry()`, and `find_section()`.

## Control Flow
During module loading, relocation code uses the architecture-specific state to track PLT sections for core and init text, and emits veneer entries when direct branches or ADRP relocations cannot safely reach their targets. `is_forbidden_offset_for_adrp()` also encodes a CPU workaround constraint where certain low-page offsets near 4K boundaries are unsafe on affected cores.

## Dependencies
Depends on generic module-loader types, ELF section metadata, CPU capability checks for workaround 843419, and the AArch64 PLT veneer instruction format.

## Integration Points
Integrated by the arm64 module loader and dynamic ftrace trampoline allocation, which both need extra text sections and synthesized branch veneers.

## Risks
Module relocation bugs manifest as late branch failures in loadable code. The PLT entry format, section accounting, and ADRP workaround checks all need to stay synchronized with the relocation engine and the actual processor errata model.

## Test/Build Signals
Signals are successful loading of far-branch modules, working dynamic ftrace on modules, and no relocation-time warnings or runtime crashes from veneer generation.
