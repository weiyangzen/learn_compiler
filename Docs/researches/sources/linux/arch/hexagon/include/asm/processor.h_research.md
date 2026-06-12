# Research: sources/linux/arch/hexagon/include/asm/processor.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/processor.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_PROCESSOR_H`, `INIT_THREAD`, `cpu_relax`, and `TASK_UNMAPPED_BASE`.

## Important APIs/Data Structures
Primary callable surface: `start_thread`, and `__get_wchan`. Important types or declarations: `struct task_struct`, `struct pt_regs`, `struct thread_struct`, `struct hexagon_switch_stack`, and `struct`. Important constants/macros: `_ASM_PROCESSOR_H`, `INIT_THREAD`, `cpu_relax`, `TASK_UNMAPPED_BASE`, `task_pt_regs`, `KSTK_EIP`, and `KSTK_ESP`. Direct dependencies exposed in the file include `asm/mem-layout.h`, `asm/registers.h`, and `asm/hexagon_vm.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `asm/mem-layout.h`, `asm/registers.h`, and `asm/hexagon_vm.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_PROCESSOR_H`, `INIT_THREAD`, `cpu_relax`, and `TASK_UNMAPPED_BASE` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
