# Research: sources/linux/drivers/pci/controller/pci-hyperv.c

## Purpose

`pci-hyperv.c` is the Hyper-V virtual PCI front-end driver. It exposes PCI Express root buses in a Linux guest for devices or SR-IOV VFs passed through by the Hyper-V parent partition. The driver translates Linux PCI host-bridge, config-space, hotplug, resource, MSI/MSI-X, power, suspend, and resume operations into Hyper-V VMBus protocol messages and, on x86, interrupt-retargeting hypercalls.

Each Hyper-V vPCI bus is modeled as a root PCI bus in a unique PCI domain. The implementation does not emulate conventional bridges or INTx line interrupts; it focuses on message-signaled interrupts, Hyper-V-managed BAR/resource assignment, and a paravirtual config block backchannel.

## Important APIs and Data Structures

- `enum pci_protocol_version_t` and `pci_protocol_versions[]` define negotiated Hyper-V vPCI protocol versions 1.1 through 1.4, with probing from newest to oldest.
- `enum pci_message_type` enumerates VMBus protocol operations such as `PCI_QUERY_PROTOCOL_VERSION`, `PCI_BUS_RELATIONS`, `PCI_QUERY_RESOURCE_REQUIREMENTS`, `PCI_BUS_D0ENTRY`, `PCI_RESOURCES_ASSIGNED*`, `PCI_CREATE_INTERRUPT_MESSAGE*`, `PCI_READ_BLOCK`, `PCI_WRITE_BLOCK`, `PCI_EJECT`, and `PCI_INVALIDATE_BLOCK`.
- `union win_slot_encoding` converts between Hyper-V's Windows slot representation and Linux `devfn`; helpers are `devfn_to_wslot()` and `wslot_to_devfn()`.
- Protocol packet structures include `pci_version_request`, `pci_bus_relations`, `pci_bus_relations2`, `pci_q_res_req_response`, `pci_bus_d0_entry`, `pci_resources_assigned`, `pci_resources_assigned2`, `pci_create_interrupt*`, `pci_delete_interrupt`, `pci_read_block`, and `pci_write_block`.
- `struct hv_pcibus_device` is the per-root-bus state: host bridge, protocol version, state machine, VMBus device, config window resources, MMIO windows, child lists, pending device relations, IRQ domain, ordered workqueue, and config-space locking.
- `struct hv_pci_dev` is the per-child function state: refcount, slot object, Hyper-V description, hot-remove work, config block invalidation callback, and probed BAR masks.
- `struct hv_pci_compl`, `struct pci_packet`, and specialized completion contexts bind VMBus transaction IDs to stack-resident completion handlers.
- `hv_pcifront_ops` implements Linux `struct pci_ops` via `hv_pcifront_read_config()` and `hv_pcifront_write_config()`.
- `hv_pcie_msi_parent_ops`, `hv_msi_irq_chip`, and `hv_pcie_domain_ops` implement the MSI parent/domain layer and compose MSI messages through Hyper-V.
- `hvpci_block_ops` is populated at module init with `hv_read_config_block()`, `hv_write_config_block()`, and `hv_register_block_invalidate()` for VF/PF backchannel users.

## Control Flow

Initialization starts in `init_hv_pci_drv()`: it verifies Hyper-V and VMBus presence, initializes the architecture-specific IRQ chip/domain support, installs config block operations, and registers `hv_pci_drv` with VMBus.

`hv_pci_probe()` is the main bring-up path. It allocates a `pci_host_bridge` and `hv_pcibus_device`, chooses a PCI domain from the VMBus instance GUID, initializes lists, locks, requestor callbacks, and an ordered workqueue, opens the VMBus channel, negotiates the protocol with `hv_pci_protocol_negotiation()`, allocates/maps the config MMIO window, creates an MSI IRQ domain, queries child relations, enters D0, allocates bridge MMIO windows, sends resource-assigned messages, prepopulates BARs, scans the root bus, assigns NUMA nodes and PCI slot names, and finally adds devices.

Incoming VMBus packets are processed by `hv_pci_onchannelcallback()`. Completion packets look up a `pci_packet` by transaction ID and invoke its completion callback under requestor locking. Data packets dispatch bus relations to `hv_pci_devices_present()` or `hv_pci_devices_present2()`, eject messages to `hv_pci_eject_device()`, and config block invalidations to registered per-device callbacks.

Device discovery is deferred through `hv_pci_start_relations_work()` and `pci_devices_present_work()`. The work item keeps only the latest pending relations list, marks current children missing, creates new `hv_pci_dev` objects via `new_pcichild_device()` after querying BAR requirements, removes stale children, then either rescans an installed bus or completes the early resource survey used during probe.

Config-space reads and writes route through `hv_pcifront_read_config()` and `hv_pcifront_write_config()`. They find the child by Windows slot, synthesize selected read-only fields from Hyper-V-provided descriptions, force interrupt line/pin to zero, and otherwise select the function in a two-page config window protected by `config_lock`. Depending on `hbus->use_calls`, accesses use either direct MMIO or Hyper-V MMIO read/write hypercalls.

MSI/MSI-X setup enters through `hv_compose_msi_msg()`. The driver selects the correct protocol packet version, sends `PCI_CREATE_INTERRUPT_MESSAGE*`, waits by polling while IRQ locks are held, stores the returned translated interrupt descriptor in `irq_data->chip_data`, and fills the Linux `msi_msg`. `hv_irq_unmask()` retargets the interrupt on x86 through `hv_arch_irq_unmask()` and then unmasks the parent IRQ. `hv_msi_free()` sends `PCI_DELETE_INTERRUPT_MESSAGE`.

Remove and power management paths reverse the setup. `hv_pci_remove()` marks the bus removing, stops/removes the root bus, sends resource-release and D0-exit messages, closes VMBus, unmaps config space, frees windows/domains, and drops bus state. `hv_pci_suspend()` prevents new work before closing the channel. `hv_pci_resume()` reopens VMBus, renegotiates the previous protocol version, re-enters D0, resends resources, prepopulates BARs, and restores MSI remapping state with `hv_pci_restore_msi_state()`.

## Dependencies

This driver depends on the Hyper-V guest stack (`linux/hyperv.h`, `asm/mshyperv.h`, VMBus channel APIs, Hyper-V hypercalls), PCI core host-bridge and config APIs, MSI/IRQ domain infrastructure, ACPI/OF IRQ discovery on arm64, and architecture-specific x86 vector or arm64 GIC interrupt domains. It also uses kernel workqueues, completions, spinlocks, mutexes, refcounts, resource allocation, and NUMA helpers.

## Integration Points

- Registers as a VMBus driver for `HV_PCIE_GUID`.
- Creates Linux PCI root buses with `pci_scan_root_bus_bridge()`, `pci_bus_assign_resources()`, and `pci_bus_add_devices()`.
- Exposes MSI domains to devices through `dev_set_msi_domain(&hbus->bridge->dev, hbus->irq_domain)`.
- Integrates with PCI hotplug/rescan/remove through `pci_lock_rescan_remove()`, `pci_scan_child_bus()`, `pci_stop_and_remove_bus_device()`, and root bus removal.
- Publishes Hyper-V config block operations through `hvpci_block_ops`.
- Uses Hyper-V VMBus requestor transaction ID storage; correctness depends on matching stack-based completion packets to outstanding request IDs.
- On x86, retargets interrupts with `HVCALL_RETARGET_INTERRUPT` or maps MSI interrupts in nested-root scenarios.

## Risks

- Several paths use stack-resident completion contexts tied to VMBus request IDs. Timeout, rescind, callback concurrency, or stale transaction IDs can produce use-after-return hazards; the driver contains explicit requestor removal and workqueue flushing to mitigate this.
- Config-space access serializes a shared selector page with `config_lock`; missing barriers or unprotected access would read/write the wrong function.
- MSI composition may run with IRQ locks held, so it cannot sleep and must poll the channel callback manually. This is complex and sensitive to channel closure and device disappearance.
- Protocol differences affect packet formats and CPU affinity encoding. Version negotiation or message-size errors can break interrupt setup or resource transitions.
- Hot-add/hot-remove races are handled by an ordered workqueue and state checks; regressions could double-free child state, leave slots behind, or call into a closed VMBus channel.
- BAR prepopulation and resource-release ordering are important for hibernation, kdump, and Hyper-V host state cleanup.
- The driver intentionally reports no INTx support; devices requiring legacy line interrupts will not work through this front-end.

## Test and Build Signals

- Build coverage requires Hyper-V PCI support with `CONFIG_HYPERV`, PCI, MSI, IRQ domains, and either x86 or arm64 architecture support. x86 and arm64 compile different IRQ-domain paths.
- Runtime smoke signals include successful `hv_pci_probe()`, protocol negotiation, D0 entry, relation query, bridge-window allocation, and root-bus scan messages.
- Device enumeration can be validated by checking that passed-through devices appear under a nonzero PCI domain, have BARs assigned, and get MSI/MSI-X vectors.
- Hotplug testing should cover repeated `PCI_BUS_RELATIONS*`, ejection, block invalidation callbacks, and rescind/channel-close behavior.
- Suspend/resume and hibernation need explicit testing because resources and MSI mappings are recreated after VMBus reopen.
- Failure logs of interest include "Revision mismatch", "Failed to build an MSI IRQ domain", "query resource requirements failed", "Request for interrupt failed", "PCI Pass-through VSP failed D0 Entry", and invalid transaction ID warnings.
