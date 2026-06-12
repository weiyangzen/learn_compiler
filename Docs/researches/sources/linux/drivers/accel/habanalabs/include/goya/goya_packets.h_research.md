# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya_packets.h

## Purpose
Defines the wire format for Goya command packets submitted to hardware. This is the packet grammar that higher-level queue-building code must serialize correctly.

## Important APIs/Data Structures
- `enum packet_id` enumerates packet kinds such as register writes, DMA, messages, fences, NOP, and STOP.
- `struct goya_packet` provides the shared header-plus-payload framing.
- Packet payload structs include `packet_wreg32`, `packet_wreg_bulk`, `packet_msg_long`, `packet_msg_short`, `packet_msg_prot`, `packet_fence`, `packet_lin_dma`, and `packet_cp_dma`.
- Macros such as `PACKET_HEADER_PACKET_ID_*`, `GOYA_PKT_CTL_*`, `GOYA_PKT_WREG32_CTL_*`, and `GOYA_PKT_LIN_DMA_CTL_*` define bit encodings for headers and control words.

## Control Flow
This header has no runtime logic. Control flow lives in packet producers and validators that:
1. Select a `packet_id`.
2. Populate the matching packet struct.
3. Encode control bits through the provided masks and shifts.
4. Push the serialized packet stream to a device queue.

## Dependencies
- Includes `<linux/types.h>` for endianness-aware integer types.
- Depends on queue submission code elsewhere to allocate packet buffers and obey little-endian field encoding.

## Integration Points
- Command submission code can cast buffer memory to these structs when composing hardware work.
- Validation code can inspect `struct goya_packet.header` and decode `PACKET_HEADER_PACKET_ID_MASK`.
- DMA, register programming, synchronization, and firmware messaging all share this contract.

## Risks
- Field packing errors are high impact because hardware consumes the binary format directly.
- The flexible array members in `packet_wreg_bulk` and `struct goya_packet` require careful size accounting.
- Endianness is explicit through `__le32` and `__le64`; native-endian writes would be incorrect on paper even if current platforms hide the issue.

## Test/Build Signals
- Build-time signal comes from struct consumers compiling against the expected field names.
- Runtime signals are correct queue execution, working DMA operations, and absence of device-side packet validation faults.
