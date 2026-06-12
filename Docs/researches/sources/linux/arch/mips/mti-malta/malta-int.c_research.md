# Research: sources/linux/arch/mips/mti-malta/malta-int.c

## Purpose
Initializes and dispatches Malta interrupt infrastructure across several system-controller variants. It reserves i8259 IRQ descriptors, sets up controller-specific interrupt acknowledgement, and wires a fatal CoreHi interrupt handler.

## Important APIs/data structures
- `mips_pcibios_iack()` performs a PCI interrupt acknowledge cycle through MSC, GT64120, or Bonito hardware.
- `corehi_irqdispatch()` dumps controller state and dies on unexpected CoreHi interrupts.
- `corehi_handler()` is the requested Linux IRQ handler wrapper.
- `arch_init_irq()` reserves legacy virqs, sets i8259 polling, calls `irqchip_init()`, optionally initializes MSC interrupt maps, and requests the CoreHi IRQ.
- Uses `msc_irqmap[]` and `msc_eicirqmap[]` for non-GIC Malta interrupt wiring.

## Control flow
IRQ init first reserves the i8259 virtual range so hierarchical irqchip probing cannot steal it. It then initializes irqchips, adds MSC interrupt controllers for supported system controllers, determines where CoreHi is delivered based on GIC/VEIC state, and finally requests a non-threaded handler that panics after dumping diagnostic registers.

## Dependencies
Depends on irqchip core, i8259 support, Malta and MSC/GT/Bonito controller headers, OF IRQ setup, and MIPS CPU interrupt plumbing.

## Integration points
`arch_init_irq()` is the Malta board’s interrupt entry hook. Later timer and device setup assume this wiring, and `mips_pcibios_iack()` is handed to the i8259 layer as the board-specific polling callback.

## Risks
The code mixes several interrupt-controller topologies and has a fatal path for unexpected CoreHi delivery. A wrong controller-type decision or virq reservation failure can break all downstream interrupt routing.

## Test/build signals
Warnings on i8259 virq reservation and errors requesting CoreHi are the main runtime signals. Functional testing needs board boot with device interrupts, timer interrupts, and optionally GIC/VEIC variants.
