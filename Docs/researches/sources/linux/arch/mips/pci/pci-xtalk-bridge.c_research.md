# Research: sources/linux/arch/mips/pci/pci-xtalk-bridge.c

## Purpose
This file implements PCI support for SGI Xtalk Bridge ASIC systems. It handles PCI config-space access for both ordinary devices and the broken IOC3, maps interrupts through a custom IRQ domain, provides DMA address translation, and encodes board-specific bridge slot/IOC3 wiring conventions.

## Important APIs/data structures
- `phys_to_dma()` / `dma_to_phys()`: platform DMA mapping helpers for bridge-based systems.
- `ioc3_cfg_rd()` / `ioc3_cfg_wr()`: emulated config-space accessors for IOC3’s incomplete register implementation.
- `pci_conf0_*` and `pci_conf1_*`: root-bus and subordinate-bus config-space access paths.
- `struct pci_ops bridge_pci_ops`: bridge config-space operations.
- IRQ-domain support via `bridge_domain_alloc()`, `bridge_domain_activate()`, `bridge_map_irq()`, and `struct irq_chip bridge_irq_chip`.
- `struct bridge_irq_chip_data`: per-IRQ state for affinity and address programming.

## Control flow
Config-space operations choose type 0 for root-bus accesses and type 1 for subordinate buses. Each path first probes vendor/device ID; if the target is an IOC3, the code diverts into the emulation helpers, otherwise it performs sized reads or writes with bridge byte-lane swapping accounted for. IRQ handling is managed through a custom hierarchical domain: allocation stores bridge/nasid/pin metadata, activation programs bridge interrupt address, enable, mode, and device routing registers, and `bridge_map_irq()` lazily allocates and caches IRQs per slot/pin mapping. The file also contains helper routines that stamp known IOC3 subsystem IDs and interrupt mappings for various SGI boards/modules.

## Dependencies
- SGI bridge-controller data structures and register access macros from `asm/pci/bridge.h`.
- Low-level fault-safe memory access helpers `get_dbe()` / `put_dbe()`.
- Linux IRQ domain, CRC16, NVMEM, and platform data support, plus SGI-specific interrupt allocation helpers.

## Integration points
- Supplies DMA translation hooks for devices behind Xtalk bridges.
- Integrates with the Linux IRQ subsystem through a custom IRQ chip/domain layered over parent interrupts.
- Uses PCI fixups to disable byte swapping on IOC3 devices.
- Board setup code elsewhere selects one of the `bridge_setup_*` helpers to populate slot wiring and subsystem IDs.

## Risks
- IOC3 handling is explicitly compensating for severely broken hardware and depends on emulating only the subset needed by enumeration.
- Interrupt mapping assumes a 1:1 slot-to-pin model once translated through `int_mapping`, which may not hold for unexpected bridge wiring.
- The mix of root-bus type-0 and subordinate type-1 access is delicate and relies on accurate bridge register programming.
- Several bridge setup conventions are hard-coded per board type, making maintenance brittle.

## Test/build signals
- Successful enumeration of IOC3 devices without bogus config-space failures is a strong runtime signal.
- Interrupt functionality depends on correct domain activation and bridge register programming; device IRQ delivery is the main integration test.
- NUMA affinity updates can be observed through interrupt retargeting on systems built with `CONFIG_NUMA`.
