# Research: sources/linux/drivers/ntb/hw/epf/ntb_hw_epf.c

## Purpose
This file implements the host-side NTB driver for PCI endpoint-function backed NTB devices. It communicates with endpoint firmware through a control BAR command/status protocol and exposes the endpoint as a standard NTB device.

## Important APIs/Data Structures
`struct ntb_epf_dev` stores the embedded `struct ntb_dev`, device pointer, command mutex, platform BAR map, memory-window/scratchpad/doorbell counts, mapped control/doorbell/peer-scratchpad regions, scratchpad offsets, current doorbell value, and valid mask. `ntb_epf_ops` implements NTB operations for link control/status, memory windows, scratchpads, doorbells, and peer address discovery.

The command protocol uses control registers such as `NTB_EPF_COMMAND`, `NTB_EPF_ARGUMENT`, `NTB_EPF_CMD_STATUS`, and commands like `CMD_CONFIGURE_DOORBELL`, `CMD_CONFIGURE_MW`, `CMD_LINK_UP`, and `CMD_LINK_DOWN`.

## Control Flow
Probe rejects PCI bridge functions, allocates the private device, selects a BAR map from PCI ID driver data, initializes the NTB structure and command mutex, enables PCI, requests regions, sets DMA mask, maps the config/control BAR, maps or derives peer scratchpad space, maps the doorbell BAR, initializes IRQ vectors and endpoint doorbell configuration, reads memory-window and scratchpad counts, validates memory-window count, and registers the NTB device.

Commands to the endpoint are serialized by `ntb_epf_send_command()`, which writes argument and command registers, polls command status for OK/error with a one-second timeout, clears status, and returns. IRQ initialization allocates MSI-X if possible, then MSI, requests one vector for link events plus vectors for doorbells, configures endpoint doorbells, and records `db_count`. The ISR translates vector zero into `ntb_link_event()` and other vectors into `ntb_db_event()`.

Memory-window setup writes address and size registers before sending `CMD_CONFIGURE_MW`; teardown sends `CMD_TEARDOWN_MW`. Link enable/disable send link commands. Peer doorbell set reads endpoint-provided doorbell data/offset/entry size and writes the peer doorbell BAR. Removal unregisters the NTB device, tears down endpoint doorbells/IRQs, unmaps BARs, and releases PCI resources.

## Dependencies
This file depends on PCI, MSI/MSI-X allocation, MMIO accessors, delays, mutexes, NTB core APIs, and endpoint firmware implementing the expected control register ABI. Supported PCI IDs include TI J721E, NXP/Freescale 0x0809, and Renesas 0x0030 with platform-specific BAR maps.

## Integration Points
It registers as a PCI driver and then with the NTB core through `ntb_register_device()`. NTB clients call into `ntb_epf_ops`. Hardware/firmware integration is through the endpoint control BAR, doorbell BAR, scratchpad area, and command/status ABI.

## Risks
`ntb_epf_send_command()` busy-polls with small sleeps for up to one second and depends on firmware clearing/setting status correctly. Error returns from `ntb_epf_send_command()` are ignored in `ntb_epf_mw_set_trans()` and `ntb_epf_mw_clear_trans()` currently initializes `ret` to zero without assigning the command result. Some BAR maps use `NO_BAR` for unsupported windows, so index validation and memory-window count must stay aligned. Doorbell numbering uses vector zero for link and `irq_no + 1` for `db_val`, which clients must interpret through the valid mask.

## Test/Build Signals
Build requires `CONFIG_NTB_EPF`, PCI, MSI support for practical use, and NTB core. Runtime tests should verify probe on each supported PCI ID map, command timeout/error handling, MSI-X and MSI paths, link vector event, doorbell vectors, scratchpad local/peer read-write, memory-window configure/teardown, peer doorbell writes, and cleanup on probe failure and remove.
