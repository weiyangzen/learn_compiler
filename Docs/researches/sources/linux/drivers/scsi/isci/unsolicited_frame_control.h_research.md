# Research: sources/linux/drivers/scsi/isci/unsolicited_frame_control.h

## Purpose
Defines the ISCI unsolicited-frame memory layout and state model used to receive controller-DMAed frames outside the normal request path.

## Important APIs/Data Structures
Important definitions include `SCU_UNSOLICITED_FRAME_HEADER_DATA_DWORDS`, `SCI_UFI_BUF_SIZE`, `enum unsolicited_frame_state`, `struct scu_unsolicited_frame_header`, `struct sci_unsolicited_frame`, `struct sci_uf_header_array`, `struct sci_uf_buffer_array`, `struct sci_uf_address_table_array`, and `struct sci_unsolicited_frame_control`. States distinguish hardware-available empty buffers, software-owned buffers, and released buffers blocked by earlier in-use frames.

## Control Flow
The header establishes the layout consumed by `unsolicited_frame_control.c`: a contiguous DMA allocation is split into frame payloads, frame headers, and a hardware address table. Consumers move frame state from empty to in-use elsewhere, then to released, and finally back to empty when queue ordering permits.

## Dependencies
Depends on `isci.h` for SCU frame-count and buffer-size constants plus Linux DMA types. The header format mirrors silicon-defined unsolicited frame metadata, including bitfields for IIT presence, protocol type, address-frame marker, and connection rate.

## Integration Points
Used by the ISCI host and controller event paths to interpret unsolicited SMP/STP/SSP frames and to program hardware buffer addresses. The get pointer in `struct sci_unsolicited_frame_control` is the software mirror of the hardware UF queue get pointer.

## Risks
Bitfield layout and alignment must match the controller ABI. The address table stores 64-bit physical pointers, so truncation or misalignment would break DMA. State transitions are order-sensitive because hardware cannot be advanced past older frames still held by software.

## Test/Build Signals
Compile coverage comes from the ISCI driver. Runtime validation should check header bit interpretation, DMA address-table programming, queue wrap behavior, and that frame buffers are not reused before all earlier frames are released.
