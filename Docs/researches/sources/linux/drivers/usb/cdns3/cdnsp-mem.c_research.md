# Research: sources/linux/drivers/usb/cdns3/cdnsp-mem.c

## Purpose
This file owns CDNSP DMA-visible memory and hardware context setup. It allocates and frees ring segments, command/event/transfer rings, stream rings, device/input contexts, the device context base address array, event ring segment table, endpoint contexts, port arrays, and endpoint stream bookkeeping.

## Important APIs/Data Structures
Exported helpers include `cdnsp_initialize_ring_info()`, `cdnsp_free_endpoint_rings()`, `cdnsp_ring_expansion()`, `cdnsp_get_input_control_ctx()`, `cdnsp_get_slot_ctx()`, `cdnsp_get_ep_ctx()`, `cdnsp_dma_to_transfer_ring()`, `cdnsp_alloc_stream_info()`, `cdnsp_copy_ep0_dequeue_into_input_ctx()`, `cdnsp_setup_addressable_priv_dev()`, `cdnsp_endpoint_init()`, `cdnsp_endpoint_zero()`, `cdnsp_mem_cleanup()`, and `cdnsp_mem_init()`. It manipulates `struct cdnsp_segment`, `cdnsp_ring`, `cdnsp_stream_info`, `cdnsp_container_ctx`, `cdnsp_slot_ctx`, `cdnsp_ep_ctx`, `cdnsp_erst`, and `cdnsp_device_context_array`.

## Control Flow
`cdnsp_mem_init()` programs controller configuration, allocates the DCBAA, DMA pools, command ring, event ring, ERST, interrupter registers, port arrays, and private device contexts. Endpoint initialization allocates a transfer ring, computes endpoint context fields from descriptors and gadget speed, and optionally allocates bulk streams. Ring expansion allocates additional segments, updates stream DMA mappings if needed, and links segments into the existing ring. Cleanup reverses allocation order and clears port/active state.

## Dependencies
The file depends on Linux DMA mapping, DMA pools, slab allocation, USB descriptor helpers, radix trees through CDNSP structures, local `cdnsp-gadget.h`, and trace calls. It also depends on `cdnsp_find_next_ext_cap()` and TRB DMA helpers declared in the shared header.

## Integration Points
Gadget initialization calls `cdnsp_mem_init()` before registering endpoints. Endpoint enable calls `cdnsp_endpoint_init()` and endpoint disable calls `cdnsp_endpoint_zero()` plus `cdnsp_free_endpoint_rings()`. Ring event processing uses `cdnsp_dma_to_transfer_ring()` to map transfer-event DMA addresses back to stream or endpoint rings.

## Risks
Allocation failure paths must release coherent memory and DMA pools in the correct order. Stream support depends on radix-tree mappings from TRB segment DMA addresses; stale mappings would misroute completions. Endpoint interval, burst, mult, ESIT, and max-packet calculations must match USB speed and descriptor rules. Bounce-buffer and ring segment alignment are hardware-sensitive.

## Test/Build Signals
Build signals include successful references to DMA pool APIs and descriptor helpers. Runtime signals include controller startup without allocation errors, discovered USB2/USB3 ports, valid EP0 address context setup, endpoint enable for bulk/interrupt/isoc, stream-capable bulk endpoint operation, and clean `cdnsp_mem_cleanup()` on removal or init failure.
