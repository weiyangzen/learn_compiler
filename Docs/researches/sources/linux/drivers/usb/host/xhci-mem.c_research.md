# Research: sources/linux/drivers/usb/host/xhci-mem.c

## Purpose

This file owns most xHCI memory management. It allocates and frees TRB rings, ring segments, command/event interrupter resources, device/input contexts, stream contexts, virtual-device state, endpoint context initialization, scratchpads, roothub port arrays, bandwidth tracking structures, and top-level controller memory.

## Important APIs and data structures

- Ring APIs: `xhci_ring_alloc()`, `xhci_ring_init()`, `xhci_ring_free()`, `xhci_ring_expansion()`, `xhci_free_endpoint_ring()`, and `xhci_initialize_ring_info()`.
- Context APIs: `xhci_alloc_container_ctx()`, `xhci_free_container_ctx()`, `xhci_get_input_control_ctx()`, `xhci_get_slot_ctx()`, `xhci_get_ep_ctx()`, `xhci_alloc_port_bw_ctx()`, and `xhci_free_port_bw_ctx()`.
- Stream APIs: `xhci_alloc_stream_info()`, `xhci_free_stream_info()`, `xhci_dma_to_transfer_ring()`, `xhci_setup_streams_ep_input_ctx()`, and `xhci_setup_no_streams_ep_input_ctx()`.
- Device/endpoint APIs: `xhci_alloc_virt_device()`, `xhci_free_virt_device()`, `xhci_free_virt_devices_depth_first()`, `xhci_setup_addressable_virt_dev()`, `xhci_endpoint_init()`, `xhci_endpoint_zero()`, `xhci_endpoint_copy()`, `xhci_slot_copy()`, `xhci_update_bw_info()`, and `xhci_clear_endpoint_bw_info()`.
- Command/interrupter APIs: `xhci_alloc_command()`, `xhci_alloc_command_with_ctx()`, `xhci_free_command()`, `xhci_create_secondary_interrupter()`, `xhci_remove_secondary_interrupter()`, `xhci_add_interrupter()`, `xhci_mem_init()`, and `xhci_mem_cleanup()`.

## Control flow

Top-level initialization in `xhci_mem_init()` allocates the device-context base address array, DMA pools for ring segments, device contexts, stream contexts, and port bandwidth contexts, then allocates the command ring, primary interrupter/event ring, scratchpads, and roothub port arrays. On any failure it halts/resets the controller and calls `xhci_mem_cleanup()`.

Ring allocation creates a circular linked list of DMA-backed segments and converts final TRBs into link TRBs for producer rings. Ring expansion allocates extra segments, updates stream DMA-to-ring radix mappings when needed, and splices the new segments after the enqueue segment. Stream allocation creates a stream context array, allocates stream rings for stream IDs 1..N-1, stores stream ring DMA pointers in the array, and tracks TRB DMA address ranges in a radix tree for transfer-event lookup.

Virtual-device allocation creates input/output contexts, endpoint-zero ring, command objects, TT info, and DCBAA entries. Endpoint initialization computes endpoint type, interval, max packet, burst, mult, max ESIT payload, average TRB length, and dequeue pointer, then populates xHCI endpoint contexts and bandwidth info. Interrupter allocation creates an event ring plus ERST and programs runtime interrupter registers in `xhci_add_interrupter()`.

Cleanup reverses these allocations: interrupters, command ring and command queue, virtual devices, DMA pools, DCBAA, scratchpads, bandwidth state, roothub port arrays, port capability PSI arrays, and interrupter arrays.

## Dependencies

The file depends on Linux DMA pools/coherent DMA, radix trees, USB descriptors, PCI helpers, and core xHCI register/context/ring definitions. It includes `xhci-debugfs.h` so virtual-device and endpoint lifetime can be mirrored in debugfs. It uses extended-capability scanning and protocol parsing macros to build roothub port arrays.

## Integration points

`xhci_mem_init()` and `xhci_mem_cleanup()` are core controller start/stop hooks. Device allocation feeds address-device, configure-endpoint, reset, and disable-slot command flows. Endpoint context setup is consumed by USB endpoint add/drop/check-bandwidth paths, including platform quirks such as MediaTek scheduling. Debugfs hooks create and remove slot/endpoint views as virtual devices change. Secondary interrupter APIs are exported for subsystems that need additional xHCI interrupters.

## Risks

The file has broad blast radius: allocation failure unwinds must leave no programmed stale DMA pointers, and cleanup must tolerate partial initialization. Context size depends on 32-byte versus 64-byte xHCI contexts. Stream radix-tree mappings rely on DMA alignment and must be updated on ring expansion. Endpoint interval and bandwidth calculations are speed/type-specific and affect scheduling correctness. Scratchpads and DCBAA are hardware-visible. This snapshot includes duplicated lines around context allocation and interrupter cleanup, which are direct build-review signals.

## Test/build signals

Build signal is successful xHCI compilation with streams, debugfs, PM, and secondary interrupter exports. Runtime signals include successful controller initialization, valid command/event rings, correct roothub USB2/USB3 port counts from protocol capabilities, device enumeration through address/configure, bulk-stream allocation and teardown, ring expansion without lost mappings, clean shutdown after partial-init failure, and leak-free remove/unbind.
