# Research: sources/linux/arch/sparc/kernel/prom_irqtrans.c

## Purpose
This file assigns Open Firmware device nodes to interrupt-translation strategies on SPARC64 platforms. It knows how different PCI, SBUS, central, and virtual-device controllers map device INOs to Linux IRQs and how some chips require DMA write-synchronization pre-handlers.

## Important APIs/Data Structures
- Controller-specific initializers and builders: `psycho_*`, `sabre_*`, `schizo_*`, `tomatillo_*`, `pci_sun4v_*`, `fire_*`, `sbus_*`, `central_*`, `sun4v_vdev_*`.
- Data carriers: `struct sabre_irq_data`, `struct schizo_irq_data`, `struct fire_irq_data`, `struct irq_trans`.
- Top-level entrypoint: `irq_trans_init(struct device_node *dp)`.
- Shared controller contract: each node receives an `of_irq_controller` with an `irq_build` function and `data` payload.

## Control Flow
Each `*_irq_trans_init()` allocates an `of_irq_controller`, installs a builder callback, and extracts controller register bases or IDs from the node’s `reg` or `bus-range` properties. Builder callbacks mask or reinterpret INOs, derive IMAP/ICLR addresses, and call `build_irq()` or `sun4v_build_irq()`. Sabre and Tomatillo paths optionally install pre-handlers that drain or synchronize DMA before the final IRQ handler runs. `irq_trans_init()` is the dispatcher: it matches a node’s `model` or `compatible` property against the PCI controller table, falls back to SBUS/central/sun4v virtual-device heuristics, and installs the corresponding translation logic.

## Dependencies
- OF node/property APIs and platform-device lookup.
- Low-level interrupt helpers: `build_irq()`, `irq_install_pre_handler()`, `sun4v_build_irq()`.
- UPA/ASI register accessors and PROM early allocation.

## Integration Points
The file complements `prom_64.c`’s OF tree construction by attaching interrupt-translation state directly to `device_node` objects. PCI controller drivers and SBUS code later rely on `dp->irq_trans` when instantiating devices and decoding OF interrupt descriptions. `psycho_common.c` and `sbus.c` implement related controller behavior on the runtime side, while this file handles the OF-to-IRQ mapping phase.

## Risks
The logic is highly chip-specific and uses hard-coded register offsets, INO encodings, and firmware property assumptions. A wrong match in `pci_irq_trans_table`, bad `reg` property contents, or an omitted DMA write-sync pre-handler can produce lost interrupts or stale DMA visibility. The file also halts PROM on clearly invalid SBUS IRQ encodings instead of recovering.

## Test/Build Signals
There are no tests in the file. Build signals include `CONFIG_PCI` and `CONFIG_SBUS` branches and the presence of controller tables for supported chips. Runtime signals are successful device interrupt registration on Psycho/Sabre/Schizo/Tomatillo/Fire/SBUS/sun4v systems and absence of synchronization warnings such as the Tomatillo DMA sync timeout log.
