# Research: sources/linux/arch/x86/kernel/irqinit.c

## Purpose
Coordinates the high-level architecture IRQ initialization sequence on x86. It seeds the per-CPU vector-to-descriptor map for legacy IRQs, allocates per-CPU IRQ stacks, calls platform-specific interrupt initialization hooks, and chooses between IDT-based and FRED-based vector setup.

## Important APIs/Data Structures
- Per-CPU `vector_irq` is the central map from APIC/IDT vector number to `struct irq_desc *` or vector state sentinels.
- `init_ISA_irqs()` initializes the legacy PIC path, puts the BSP LAPIC into virtual-wire mode early, and assigns the legacy chip/handler to ISA IRQ descriptors.
- `init_IRQ()` seeds the initial ISA vector mappings on CPU0, allocates the current CPU's IRQ stack, and delegates to `x86_init.irqs.intr_init()`.
- `native_init_IRQ()` performs the native x86 vector setup, including pre-vector quirks, optional FRED completion, APIC/IRQ gate installation, LAPIC system-vector assignment, and the cascade IRQ reservation.

## Control Flow
Early in boot, `init_ISA_irqs()` prepares the BSP local APIC for legacy virtual-wire routing, initializes the selected legacy PIC implementation, and tags every legacy IRQ descriptor as level-triggered with the PIC chip. `init_IRQ()` then preloads CPU0's `vector_irq[]` table with ISA vector mappings, ensures the current CPU has an IRQ stack, and lets platform hooks finish interrupt-controller setup. Finally, `native_init_IRQ()` runs native-specific pre-vector quirks, optionally completes FRED exception setup, installs APIC and external IRQ gates when the CPU is still using the IDT path, assigns LAPIC system vectors, and if the system has only the legacy PIC path reserves IRQ2 as the cascade line.

## Dependencies
Depends on generic IRQ descriptor APIs, x86 APIC/PIC/FRED support, per-CPU vector state, architecture setup hooks in `x86_init`, and the IDT-building helpers from `idt.c`.

## Integration Points
This file is the orchestration layer that ties together the low-level PIC/APIC/FRED pieces into one boot-time interrupt configuration sequence. The `vector_irq[]` table it seeds is later consumed by the common interrupt-dispatch code in `irq.c`.

## Risks
Vector setup must happen in the right order relative to stacks, IDT/FRED enablement, and controller initialization. Getting that order wrong can leave the CPU receiving interrupts before a valid dispatch path or vector map exists.

## Test/Build Signals
Build signals are successful native and FRED-conditional compilation. Runtime signals are an initialized `vector_irq[]` map, working ISA cascade handling on PIC-only systems, and successful transition into normal APIC/FRED interrupt delivery.
