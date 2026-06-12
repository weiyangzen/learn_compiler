# Research: sources/linux/arch/x86/include/asm/cpu_entry_area.h

## Purpose
Provides x86-specific interfaces for entry/exit path support. In this header, the interface is expressed through 2 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `setup_cpu_entry_areas`, `cea_set_pte`. Important types or enums: `exception_stacks`, `cea_exception_stacks`, `exception_stack_ordering`, `doublefault_stack`, `x86_hw_tss`, `cpu_entry_area`, `entry_stack_page`, `tss_struct`, `debug_store`, `debug_store_buffers`. Notable macros/constants: `_ASM_X86_CPU_ENTRY_AREA_H`, `VC_EXCEPTION_STKSZ`, `VC_EXCEPTION_STKSZ`, `ESTACKS_MEMBERS`, `CEA_ESTACK_SIZE`, `CEA_ESTACK_BOT`, `CEA_ESTACK_TOP`, `CEA_ESTACK_OFFS`, `CEA_ESTACK_PAGES`, `CPU_ENTRY_AREA_SIZE`, `__this_cpu_ist_top_va`, `__this_cpu_ist_bottom_va`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/percpu-defs.h`, `asm/processor.h`, `asm/intel_ds.h`, `asm/pgtable_areas.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs entry/exit path support includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 4 include(s), 2 declared or inline API surface(s), 12 macro/constant definition(s), header size of about 154 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
