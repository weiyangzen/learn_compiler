# Research: sources/linux/include/linux/ntb.h

## Purpose
`ntb.h` defines the core PCIe Non-Transparent Bridge (NTB) framework API. It describes NTB topologies, client/device registration, device operation vectors, context callbacks, memory windows, doorbells, scratchpads, messages, DMA device selection, peer resource indexing, and optional MSI support.

## Important APIs/Data Structures
- `enum ntb_topo`, `enum ntb_speed`, `enum ntb_width`, and default port constants describe link topology and capabilities.
- `struct ntb_client_ops`, `struct ntb_ctx_ops`, and `struct ntb_dev_ops` are the framework's callback contracts.
- `struct ntb_client` wraps a Linux `device_driver`; `struct ntb_dev` wraps a Linux `device`, PCI device, topology, operation table, context, and release synchronization.
- Registration APIs include `ntb_register_client()`, `ntb_unregister_client()`, `ntb_register_device()`, and `ntb_unregister_device()`.
- Inline wrappers cover port mapping, link control, memory windows, doorbells, scratchpads, message registers, and `ntb_get_dma_dev()`.
- `struct ntb_msi_desc` and `ntb_msi_*` helpers expose optional MSI over NTB support.

## Control Flow
Hardware drivers register an `ntb_dev` with a populated `ntb_dev_ops`. Client drivers register an `ntb_client`; the bus matches one accepting client to a device and calls probe/remove. Clients call `ntb_set_ctx()` to install event callbacks. Hardware interrupt or status paths call `ntb_link_event()`, `ntb_db_event()`, or `ntb_msg_event()`, which dispatch into the client context under framework synchronization.

## Dependencies
The header depends on completions, devices, interrupts, PCI forward declarations, DMA/resource types, spinlocks, and optional `CONFIG_NTB_MSI`. Many wrappers return `-EINVAL` or fallback defaults when optional operations are absent.

## Integration Points
NTB hardware drivers implement the ops table; transport clients such as `ntb_transport` build queue abstractions on top. Doorbells and scratchpads are used for signaling and coordination, while memory windows expose peer memory for data transfer. MSI helpers integrate with interrupt request APIs when enabled.

## Risks
`ntb_dev_ops_is_valid()` encodes required callback combinations; incomplete low-level drivers may register but fail at runtime if optional wrappers are misused. Multi-port resource indexing is subtle because physical port numbers and logical peer indices differ. Memory-window alignment and size constraints must be honored to avoid peer DMA corruption.

## Test/Build Signals
Build coverage should include `CONFIG_NTB_MSI` enabled and disabled. Runtime tests should validate client/device registration, link-up/down callbacks, doorbell masking and clearing, scratchpad read/write, memory-window translation setup/teardown, peer resource indexing on multi-port devices, and MSI trigger/request flows when supported.
