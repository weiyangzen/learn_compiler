# Research: sources/linux/drivers/usb/early/xhci-dbc.h

## Purpose
This header defines the xHCI Debug Capability register layout, DbC contexts, rings, constants, flags, and helpers used by the early xDBC driver. It is the hardware/software contract for configuring an xHCI controller as a USB debug target during early boot.

## Important APIs/Data Structures
- `struct xdbc_regs` maps DbC capability registers including doorbell, ERST, ERDP, control/status/portsc, DCCP, and device-info registers.
- TRB and table structures include `struct xdbc_trb`, `struct xdbc_erst_entry`, `struct xdbc_info_context`, `struct xdbc_ep_context`, and `struct xdbc_context`.
- Descriptor string storage is modeled by `struct xdbc_strings`.
- Ring state is held in `struct xdbc_segment` and `struct xdbc_ring`.
- `struct xdbc_state` holds all early driver state: PCI BDF, mappings, DbC registers, table/context/string buffers, event/IN/OUT rings, data buffers, flags, port number, and lock.
- Constants define packet size, ring size, endpoint IDs for AMD-style and Intel-style mappings, DbC flags, doorbell targets, and Linux Foundation debug device IDs.

## Control Flow
The header has no executable flow. Its structures are populated by `xhci-dbc.c` during early setup, then consumed for event handling and transfer queueing.

## Dependencies
It depends on Linux types and USB chapter 9 definitions. It also expects xHCI read/write helpers for `xdbc_read64()` and `xdbc_write64()` to be available through the C file's includes.

## Integration Points
- Shared only with the early xDBC implementation in this file set.
- Encodes xHCI DbC hardware layouts and debug-device descriptor values visible to a host-side debugger.
- Supports cross-vendor endpoint ID differences by defining both specification/AMD and Intel endpoint IDs.

## Risks
- Structure layout must exactly match the xHCI DbC specification; packing or field changes would corrupt hardware programming.
- Constants such as table-entry counts, max packet size, and TRB count are assumed by allocation and ring-management code.
- Endpoint ID ambiguity is handled in software; removing alternate IDs would regress Intel or AMD systems.

## Test/Build Signals
- Build validates that the xDBC C file can access all register/context definitions.
- Runtime validation is successful DbC initialization, host recognition of descriptors, event-ring operation, and IN/OUT bulk transfer completion.
