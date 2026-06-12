# Research: sources/linux/arch/x86/include/asm/desc.h

## Purpose
Implements x86 descriptor-table manipulation helpers for GDT, IDT, LDT, and TSS setup, including per-CPU mappings and paravirtual hooks.

## Important APIs/Data Structures
Key callable interfaces: `load_current_idt`, `idt_setup_early_handler`, `idt_setup_early_traps`, `idt_setup_traps`, `idt_setup_apic_and_irq_gates`, `idt_is_f00f_address`, `idt_setup_early_pf`, `idt_invalidate`. Important types or enums: `desc_struct`, `user_desc`, `gdt_page`, `ldttss_desc`, `x86_hw_tss`, `desc_ptr`, `thread_struct`, `idt_data`. Notable macros/constants: `_ASM_X86_DESC_H`, `load_TR_desc`, `load_gdt`, `load_idt`, `load_tr`, `load_ldt`, `store_gdt`, `store_tr`, `load_TLS`, `set_ldt`, `write_ldt_entry`, `write_gdt_entry`.

## Control Flow
Inline helpers build descriptor encodings, copy them into per-CPU tables, and then issue `lgdt`, `lidt`, `ltr`, or `lldt` to activate them. The header also exposes setup entry points for early IDT population.

## Dependencies
Direct dependencies are `asm/desc_defs.h`, `asm/ldt.h`, `asm/mmu.h`, `asm/fixmap.h`, `asm/irq_vectors.h`, `asm/cpu_entry_area.h`, `linux/debug_locks.h`, `linux/smp.h`, `linux/percpu.h`, `asm/paravirt.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs descriptor-table construction and activation includes this header and then calls or expands the exported names directly.

## Risks
Descriptor programming is foundational to privilege transitions and fault handling. Bad packing or wrong writable-vs-readonly table selection can crash the CPU immediately.

## Test/Build Signals
Relevant signals are compile-time coupling to 10 include(s), 8 declared or inline API surface(s), 16 macro/constant definition(s), header size of about 450 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
