# Research: sources/linux/drivers/usb/cdns3/cdnsp-gadget.h

## Purpose
This header is the shared CDNSP device-controller contract. It defines register layouts, bitfields, TRB formats, context objects, ring/segment/request structures, endpoint and device state, inline MMIO helpers, and prototypes shared by the CDNSP gadget, memory, ring, EP0, and PCI-facing code.

## Important APIs/Data Structures
Major hardware mappings include `struct cdnsp_cap_regs`, `cdnsp_op_regs`, `cdnsp_port_regs`, `cdnsp_intr_reg`, `cdnsp_run_regs`, `cdnsp_20port_cap`, `cdnsp_3xport_cap`, `cdnsp_rev_cap`, and `cdnsp_doorbell_array`. Controller software objects include `cdnsp_container_ctx`, `cdnsp_slot_ctx`, `cdnsp_ep_ctx`, `cdnsp_input_control_ctx`, `cdnsp_command`, `cdnsp_stream_ctx`, `cdnsp_stream_info`, `cdnsp_ep`, `cdnsp_device_context_array`, `cdnsp_segment`, `cdnsp_td`, `cdnsp_dequeue_state`, `cdnsp_ring`, `cdnsp_erst`, `cdnsp_request`, `cdnsp_port`, and `cdnsp_device`. It also defines TRB type IDs, completion codes, endpoint-state flags, port bits, doorbell values, context masks, and public function prototypes.

## Control Flow
The header has no active runtime flow except `cdnsp_read_64()`, `cdnsp_write_64()`, and `next_request()`. Its definitions drive control flow elsewhere: command functions use TRB type macros, endpoint configuration uses context bitfields, IRQ/event handling uses completion and event macros, and gadget operations use the container conversion macros.

## Dependencies
It includes Linux 64-bit MMIO helpers, USB gadget definitions, and IRQ definitions. The declarations require kernel list, DMA, radix tree, and USB request concepts through included headers and referenced structures.

## Integration Points
Every CDNSP implementation file in this group includes this header either directly or indirectly. It is the ABI between the driver and the controller registers, and the internal API between memory allocation, ring processing, EP0 handling, and gadget lifecycle management.

## Risks
Bitfield errors here affect all hardware programming. Structure layout comments assume controller context sizes and 32-byte/64-byte context behavior; mismatches can corrupt DMA-visible contexts. Some names encode hardware quirks, such as chicken bits and stream doorbell FIFO depth, so changes need hardware validation.

## Test/Build Signals
Compilation validates structure names, macros, and prototypes across all CDNSP translation units. Runtime signals include correct register access, valid endpoint context setup, stable command/event ring operation, successful stream endpoint handling, and trace/debug decoding that matches these constants.
