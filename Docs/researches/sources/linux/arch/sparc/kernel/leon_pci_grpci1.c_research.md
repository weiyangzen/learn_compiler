# Research: sources/linux/arch/sparc/kernel/leon_pci_grpci1.c

## Purpose
This file implements the GRPCI1 LEON PCI host bridge driver. It provides config-space accessors, host-window programming, PCI INTx and error interrupt handling, and platform-driver probing for the GRPCI1 core.

## Important APIs and Data Structures
- Hardware layout: `struct grpci1_regs` and `struct grpci1_priv`.
- PCI config accessors: `grpci1_cfg_r8/r16/r32()` and `grpci1_cfg_w8/w16/w32()`.
- Linux PCI hooks: `grpci1_read_config()`, `grpci1_write_config()`, and `grpci1_ops`.
- IRQ handling: `grpci1_pci_flow_irq()`, `grpci1_err_interrupt()`, and the mini irqchip used for virtual PCI INTx/error lines.
- Probe/init path: `grpci1_of_probe()`, `grpci1_of_driver`, and `grpci1_init()`.

## Control Flow
Probe starts in `grpci1_of_probe()`. It rejects multiple instances, validates resource count, maps APB registers, verifies host-slot mode, checks BAR1 size and byte-twisting capability, derives memory/I/O/config windows, reserves those regions, and stores a singleton `grpci1priv`.

`grpci1_hw_init()` then programs 1:1 AHB-to-PCI mappings, I/O translation, target BARs, latency/cache-line settings, and host command bits. Interrupt routing is layered: the parent LEON virq is retargeted with `leon_update_virq_handling()` to `grpci1_pci_flow_irq()`, which demultiplexes shared PCI INTx and error status into virtual child IRQs. PCI enumeration is handed off through `leon_pci_init()` with `grpci1_ops` and `grpci1_map_irq()`.

## Dependencies
- LEON IRQ helpers from `irq.h` and `leon_update_virq_handling()`.
- Generic OF/platform/PCI support plus GRPCI1 device-tree resources and properties such as `all_pci_errors`.
- LEON bypass I/O access and physical window assumptions from `<asm/leon.h>` and `<asm/io.h>`.

## Integration Points
- Uses `leon_pci_init()` as the common handoff into the PCI core.
- Depends on `irq_of_parse_and_map()` from the OF device layer for the parent interrupt.
- Exposes a `subsys_initcall()` platform driver matching `"GAISLER_PCIFBRG"` and `"01_014"`.

## Risks
- Singleton global state (`grpci1priv`) means the implementation does not support multiple cores.
- Config-space access rewrites bus selection registers directly and assumes only one accessor is active under the PCI lock.
- Interrupt demultiplexing is sensitive to GRPCI1 IRQ mode and to whether the board actually wires parity/system-error signals.

## Test/Build Signals
- `subsys_initcall(grpci1_init)` registers the platform driver early in subsystem init.
- Probe-time logging prints discovered windows and assigned IRQ topology, which are strong runtime validation signals.
- Successful PCI bus scan through `leon_pci_init()` is the main functional build signal.
