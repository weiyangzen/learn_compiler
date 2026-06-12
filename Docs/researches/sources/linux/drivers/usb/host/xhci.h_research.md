# Research: sources/linux/drivers/usb/host/xhci.h

## Purpose
`xhci.h` is the shared contract for the Linux xHCI subsystem. It defines hardware register layouts, xHCI context formats, TRB/event encodings, ring and endpoint bookkeeping, controller-private state, quirk flags, inline helpers, and cross-file prototypes used by the generic core and sibling xHCI implementation files.

## Important APIs/Data Structures
- Hardware register structs: `xhci_cap_regs`, `xhci_port_regs`, `xhci_op_regs`, `xhci_intr_reg`, `xhci_run_regs`, and `xhci_doorbell_array` map the xHCI capability, operational, runtime, interrupter, port, and doorbell register spaces.
- Context structs: `xhci_container_ctx`, `xhci_slot_ctx`, `xhci_ep_ctx`, `xhci_input_control_ctx`, `xhci_stream_ctx`, and `xhci_device_context_array` model xHCI device, input, endpoint, stream, and DCBAA contexts.
- Ring/TRB structs: `xhci_segment`, `xhci_ring`, `xhci_td`, `xhci_transfer_event`, `xhci_link_trb`, `xhci_event_cmd`, `xhci_generic_trb`, `union xhci_trb`, `xhci_erst_entry`, and `xhci_erst` define the command, transfer, event, and ERST data path.
- USB software state: `xhci_virt_device`, `xhci_virt_ep`, `xhci_stream_info`, `xhci_bw_info`, `xhci_interval_bw_table`, `xhci_root_port_bw_info`, `xhci_tt_bw_info`, `xhci_port`, `xhci_hub`, `xhci_bus_state`, and `xhci_interrupter`.
- Controller state: `struct xhci_hcd` holds the primary/shared HCDs, register pointers, cached capabilities, locks, command state, DMA pools, virtual devices, root-hub bandwidth, quirks, root hubs, debugfs, DbC, and platform-private storage.
- Bitfield macros encode command/status bits, PORTSC access values from included headers, endpoint flags, slot states, TRB types, completion codes, bandwidth constants, ring sizes, and controller quirk flags.
- Inline helpers include `hcd_to_xhci()`, `xhci_to_hcd()`, `xhci_get_usb3_hcd()`, `xhci_hcd_is_usb3()`, `xhci_read_64()`, `xhci_write_64()`, `xhci_link_chain_quirk()`, `xhci_urb_to_transfer_ring()`, and TRB/slot decode helpers.

## Control Flow
- This header has no runtime loop of its own, but it dictates how runtime code flows between modules: commands are represented by `xhci_command`, queued onto `xhci_ring`, completed through event TRBs, and tracked in `xhci_hcd::cmd_list/current_cmd`.
- Endpoint configuration flows through input control context add/drop flags, slot/endpoint context macros, and `xhci_virt_ep` staging fields such as `new_ring`, `ep_state`, stream state, and bandwidth lists.
- Transfer submission flows from a USB endpoint descriptor to an xHCI endpoint index, then to a `xhci_ring` via slot ID, endpoint index, and stream ID.
- Suspend/resume and interrupt flows are backed by `s3_save`, `xhci_interrupter` saved fields, root-hub bus state, and controller state flags.
- Root-hub and port handling use `xhci_hub`, `xhci_port`, port capabilities, and helpers to distinguish USB2 and USB3 roothub instances.

## Dependencies
- Kernel includes provide bit helpers, USB descriptors/devices, timers, kernel primitives, HCD interfaces, and 64-bit MMIO accessors.
- Local includes pull in extended-capability helpers, PCI quirks, port bit definitions, and capability-register decoding.
- Prototypes reference sibling xHCI components for memory management, ring operations, command queueing, root-hub control, endpoint stream management, debug, trace, interrupters, and power management.

## Integration Points
- `xhci.c` consumes this header for the generic HCD implementation and exports callbacks based on these declarations.
- Ring, memory, hub, trace, debugfs, platform, PCI, and sideband xHCI files share the same `struct xhci_hcd` and per-device/per-endpoint data definitions.
- The USB core integration is represented through `struct usb_hcd`, `struct usb_device`, `struct usb_host_endpoint`, `struct urb`, and `struct hc_driver` function prototypes.
- Hardware integration depends on exact struct sizes and bit encodings matching the xHCI specification; module initialization in `xhci.c` enforces selected sizes with `BUILD_BUG_ON()`.
- Platform and bus glue integrate through `xhci_get_quirks_t` and `struct xhci_driver_overrides`.

## Risks
- Hardware-facing structs and bitfield macros are ABI-like; padding, width, endian, or mask mistakes can program the controller incorrectly.
- `struct xhci_hcd` is shared by many source files, so field semantics such as state flags, command ring state, root-hub assignment, and quirk bits must remain stable.
- Quirk flags are numerous and vendor-specific; reusing or renumbering bits would silently change controller behavior.
- Inline helpers encode ownership and root-hub assumptions, especially primary versus shared HCD selection; errors here affect all callbacks.
- Ring and TRB macros depend on exact cycle-bit and segment rules; misuse can cause lost events, corrupted command queues, or stuck transfers.

## Test/Build Signals
- Successful builds of xHCI core and bus-specific drivers indicate all prototypes and shared structures remain consistent.
- The `BUILD_BUG_ON()` checks in `xhci.c` are key signals for register/context/TRB layout safety.
- Compile coverage should include `CONFIG_PM` on and off because this header changes bus suspend/resume callback declarations.
- Runtime coverage should include USB2-only, USB3-only, and shared-roothub controllers, stream-capable endpoints, SuperSpeed bandwidth paths, and controllers with major quirk flags enabled.
