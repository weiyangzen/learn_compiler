# Research: sources/linux/arch/x86/kernel/idt.c

## Purpose
Builds and manages the x86 Interrupt Descriptor Table across the early boot and fully initialized phases. It defines the canonical trap/APIC/vector gate tables, maps the final IDT read-only into the CPU entry area, and provides helpers for invalidating or extending the table before final lock-down.

## Important APIs/Data Structures
- Static descriptor tables `early_idts`, `def_idts`, `ia32_idt`, and `apic_idts` declare which low-level entry stub belongs to each vector in each boot phase.
- `idt_setup_early_traps()`, `idt_setup_traps()`, `idt_setup_early_pf()`, and `idt_setup_early_handler()` are the staged initialization entry points.
- `idt_setup_apic_and_irq_gates()` installs normal external IRQ entries, maps the IDT into the CPU entry area, reloads it, and marks the backing page read-only.
- `load_current_idt()`, `idt_invalidate()`, and `idt_install_sysvec()` are the runtime helpers for loading, nulling, or extending the not-yet-finalized IDT.
- Global `idt_table` and `idt_descr` are the actual descriptor storage and load pointer used by `lidt`.

## Control Flow
Boot begins with `idt_setup_early_handler()`, which points exception vectors at the simple early handler arrays from the startup assembly files. The next phase installs selected early traps, then `idt_setup_traps()` fills in the default architectural trap gates and optional IA32 syscall gate. On x86-64, `idt_setup_early_pf()` temporarily installs a real page-fault gate only after the early page-table growth path no longer needs the generic early handler. Finally, `idt_setup_apic_and_irq_gates()` writes APIC/system-vector descriptors, fills remaining external vectors with the generic IRQ entry stubs, maps the IDT read-only into the CPU entry area to avoid kernel-address leakage via `sidt`, reloads the descriptor, and sets the backing page read-only.

## Dependencies
Depends on low-level trap and sysvec entry symbols generated elsewhere in x86 entry code, descriptor-writing helpers, CPU entry area mapping helpers, page-protection utilities, and vector bitmaps such as `system_vectors`.

## Integration Points
This file is the central IDT constructor used by early boot, trap setup, APIC IRQ initialization, and FRED transition logic. Other x86 code calls these staged helpers at precisely chosen times to move from minimal fault recovery into the full interrupt-delivery configuration.

## Risks
Ordering is critical because early page faults and IST-backed exceptions need different handlers at different moments of boot. Once the table is mapped read-only and `idt_setup_done` is set, late modifications become bugs rather than supported operations.

## Test/Build Signals
Build signals are successful linkage of all referenced trap/sysvec entry stubs. Runtime signals include successful early-fault handling, a read-only IDT in the CPU entry area, and the expected vectors showing up in `/proc/interrupts` only once the full gate setup is complete.
