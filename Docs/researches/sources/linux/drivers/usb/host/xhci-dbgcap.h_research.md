# Research: sources/linux/drivers/usb/host/xhci-dbgcap.h

## Purpose

This header defines the data model and constants for xHCI Debug Capability support. It describes DbC MMIO registers, debug device descriptors, endpoint/request state, TTY-facing private data, and helper macros used by `xhci-dbgcap.c` and `xhci-dbgtty.c`.

## Important APIs and data structures

- `struct dbc_regs` mirrors the DbC register block: capability, doorbell, ERST size/base/dequeue, control/status/portsc, context pointer, and device-info registers.
- `struct dbc_info_context`, `struct dbc_str_descs`, and `struct dbc_str` represent the DbC info context and USB string descriptor storage.
- `enum dbc_state` defines the DbC lifecycle: disabled, initialized, enabled, connected, and configured.
- `struct dbc_ep` tracks one DbC bulk endpoint, its ring, pending requests, direction, and halt state.
- `struct dbc_port` stores the TTY-side port, read/write request pools, transmit FIFO state, tasklet, and minor-registration state.
- `struct dbc_driver` is the frontend callback table with `configure()` and `disconnect()`.
- `struct xhci_dbc` is the core DbC device object tying together registers, rings, ERST, contexts, descriptor data, state, delayed work, endpoint array, callbacks, and frontend private data.
- `struct dbc_request` represents one DbC bulk transfer request and stores buffer, DMA address, TRB reference, completion callback, status, and list nodes.

## Control flow

The header itself has no runtime flow, but its macros shape the flow in the C files. Endpoint context macros such as `dbc_bulkout_ctx()`, `dbc_bulkin_ctx()`, `dbc_bulkout_enq()`, and `dbc_bulkin_enq()` allow DbC setup code to populate hardware contexts. Direction constants `BULK_OUT` and `BULK_IN` index `xhci_dbc::eps`, while endpoint IDs `EPID_OUT` and `EPID_IN` decode transfer events. `dbc_ep_dma_direction()` converts request direction to DMA map direction for queue and completion paths.

## Dependencies

The header includes `<linux/tty.h>` and `<linux/kfifo.h>` because the DbC core structure also owns TTY frontend state. It relies on xHCI core types such as `struct xhci_hcd`, `struct xhci_ring`, `struct xhci_erst`, `struct xhci_container_ctx`, `struct xhci_ep_ctx`, and `union xhci_trb`, which are supplied by including `xhci.h` before this header in implementation files.

## Integration points

`xhci-dbgcap.c` uses nearly every definition here for hardware bring-up, event handling, sysfs, and request submission. `xhci-dbgtty.c` uses `struct dbc_port`, `struct dbc_request`, direction constants, and exported request APIs to bridge DbC transfers into Linux TTY operations. The control bits and port-change bits map directly to the xHCI debug capability register specification.

## Risks

The structures encode hardware layouts and DMA-visible contexts, so field order, sizes, endian annotations, and context offsets must match the specification. The DbC string maximums are constrained by USB string descriptor length and UTF-16 expansion. `struct dbc_port` lives in the same header as hardware-facing state, which couples TTY assumptions to core DbC support. Direction and endpoint ID constants are small integers; accidental interchange can break DMA direction, doorbell target selection, and event matching.

## Test/build signals

The strongest build signal is successful compilation of both `xhci-dbgcap.c` and `xhci-dbgtty.c` with this header. Runtime validation should confirm DbC descriptors contain default vendor/product/device/protocol values, string descriptors fit `USB_MAX_STRING_DESC_LEN`, endpoints are initialized in the expected IN/OUT slots, and request DMA directions match endpoint direction.
