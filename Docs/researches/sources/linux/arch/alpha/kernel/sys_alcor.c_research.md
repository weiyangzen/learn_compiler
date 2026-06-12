# Research: sources/linux/arch/alpha/kernel/sys_alcor.c

## Purpose
This file provides the Alpha machine-vector implementation for the Alcor and XLT systems. It covers interrupt controller programming, PCI IRQ mapping, platform-specific shutdown behavior, and machine-vector registration for these boards.

## Important APIs/Data Structures
The core interrupt object is `alcor_irq_type`, a custom `irq_chip` with enable, disable, and mask/ack methods. Key functions are `alcor_update_irq_hw()`, `alcor_enable_irq()`, `alcor_disable_irq()`, `alcor_mask_and_ack_irq()`, `alcor_isa_mask_and_ack_irq()`, `alcor_device_interrupt()`, `alcor_init_irq()`, `alcor_map_irq()`, `alcor_kill_arch()`, and `alcor_init_pci()`.

The file defines two machine vectors: `alcor_mv` and `xlt_mv`, with `ALIAS_MV(alcor)` for the Alcor alias and a direct compiled-in XLT vector.

## Control Flow
Boot-time platform selection in `setup.c` can choose one of the machine vectors defined here. During initialization, `alcor_init_irq()` either installs SRM interrupt dispatch or directly programs the GRU interrupt controller registers, sets up ISA and GRU-backed IRQ descriptors, and enables the expected polarity/trigger configuration.

Runtime device interrupts enter `alcor_device_interrupt()`, which reads the GRU summary register, iterates over set bits, and dispatches either ISA cascade handling or a specific Linux IRQ number. IRQ masking and acknowledgement update both cached software state and hardware GRU registers.

PCI setup uses `alcor_init_pci()`, which delegates to CIA PCI init and then probes for a specific Tulip device to distinguish XLT/AS500-style boards, adjusting `alpha_mv.sys.cia.gru_int_req_bits` accordingly. `alcor_kill_arch()` handles final platform shutdown interactions.

## Dependencies
The implementation depends on CIA core support, Alpha IRQ framework, generic i8259 ISA support, low-level MMIO access to GRU registers, and machine-vector macros from `machvec_impl.h`.

## Integration Points
It plugs into `setup_arch()` through the machine-vector table, into generic IRQ handling through `irq_chip` registration, and into PCI enumeration through `pci_map_irq` and `cia_init_pci()`.

## Risks
This is highly board-specific interrupt routing code. Errors in GRU bit interpretation, polarity setup, or PCI slot-to-IRQ mapping would break devices in nonobvious ways. The XLT detection path mutates machine-vector state dynamically based on observed PCI hardware, which adds another subtle dependency.

## Test/Build Signals
Strong runtime signals are successful boot on Alcor/XLT hardware, correct external interrupt delivery, working ISA cascade behavior, and correct PCI IRQ routing. Build-time signals include successful machine-vector registration and linkage against CIA and IRQ support.
