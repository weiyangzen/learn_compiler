# Research: sources/linux/arch/hexagon/include/asm/hexagon_vm.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/hexagon_vm.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `ASM_HEXAGON_VM_H`, `HVM_TRAP1_VMVERSION`, `HVM_TRAP1_VMRTE`, and `HVM_TRAP1_VMSETVEC`.

## Important APIs/Data Structures
Primary callable surface: `_K_VM_event_vector`, `__vmrte`, `__vmsetvec`, `__vmsetie`, `__vmgetie`, `__vmintop`, `__vmclrmap`, `__vmnewmap`, `__vmcache`, and `__vmgettime`. Important types or declarations: `enum VM_CACHE_OPS`, and `enum VM_INT_OPS`. Important constants/macros: `ASM_HEXAGON_VM_H`, `HVM_TRAP1_VMVERSION`, `HVM_TRAP1_VMRTE`, `HVM_TRAP1_VMSETVEC`, `HVM_TRAP1_VMSETIE`, `HVM_TRAP1_VMGETIE`, `HVM_TRAP1_VMINTOP`, `HVM_TRAP1_VMCLRMAP`, `HVM_TRAP1_VMNEWMAP`, and `HVM_TRAP1_FORMERLY_VMWIRE`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Dependencies are mostly implicit in the architecture subtree and the generic Linux interfaces this artifact targets.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `ASM_HEXAGON_VM_H`, `HVM_TRAP1_VMVERSION`, `HVM_TRAP1_VMRTE`, and `HVM_TRAP1_VMSETVEC` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
