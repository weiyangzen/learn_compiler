# Research: sources/linux/arch/powerpc/include/asm/pnv-pci.h

## Purpose
Defines the PowerNV PCI/OPAL hotplug and slot-management interface, including slot identifiers, power/presence queries, OPAL MSI helpers, and the per-slot state structure used by PowerNV hotplug code.

## Important APIs/data structures
The header provides slot-ID composition macros, OPAL query/set hooks such as `pnv_pci_get_slot_id()`, `pnv_pci_get_presence_state()`, `pnv_pci_get_power_state()`, and `pnv_pci_set_power_state()`, plus MSI helpers `pnv_opal_pci_msi_eoi()` and `is_pnv_opal_msi()`. The main data structure is `struct pnv_php_slot`, which tracks slot identity, current lifecycle state, IRQ/workqueue context, device-tree update buffers, and parent/child hotplug relationships.

## Control flow
PowerNV hotplug code resolves a slot ID from OF data, queries or changes presence/power through OPAL, and advances `pnv_php_slot.state` through initialization, registration, population, and offline phases. Asynchronous work uses the slot workqueue and `of_changeset` fields to materialize or remove the device-tree representation around hotplug events.

## Dependencies
The interface depends on Linux PCI, hotplug, IRQ, and OF types plus `opal_msg` from OPAL APIs. The state structure also assumes krefs, list heads, and workqueue semantics from the surrounding hotplug implementation.

## Integration points
It is the contract between PowerNV PCI hotplug logic, OPAL firmware, and the Linux PCI hotplug core. MSI EOI support also links PowerNV-specific interrupt handling back into generic IRQ chip flows.

## Risks
Hotplug state spans firmware, PCI core state, device-tree edits, and asynchronous work, so ordering bugs can leave a slot logically powered or populated in one layer but not another. The `PNV_PHP_FLAG_BROKEN_PDC` flag also signals hardware/firmware quirks that can force degraded behavior paths.

## Test/build signals
Build signals come from PowerNV kernels with PCI hotplug and OPAL support enabled. Runtime validation requires correct slot discovery, stable power and presence transitions, MSI completion behavior, and successful device-tree updates during actual hotplug operations.
