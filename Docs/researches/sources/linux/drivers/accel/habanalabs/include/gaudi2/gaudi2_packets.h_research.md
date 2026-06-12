# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_packets.h

## Purpose
This header defines the Gaudi2 command-packet wire format used to submit work and synchronization operations to hardware queues. It is the low-level schema for command-buffer construction and validation.

## Important APIs/Data Structures
- `PACKET_HEADER_PACKET_ID_SHIFT` and `PACKET_HEADER_PACKET_ID_MASK` define where the packet type lives in the 64-bit header.
- `enum packet_id` enumerates packet kinds such as register writes, messages, DMA, fences, waits, repeat blocks, and load/execute operations.
- `GAUDI2_PKT_CTL_*` macros define common control-bit positions like end barrier, register barrier, and message barrier.
- `struct gaudi2_packet` provides the generic `header` plus flexible `contents[]`.
- Typed packet payload structs describe each packet body: `packet_nop`, `packet_stop`, `packet_wreg32`, `packet_wreg_bulk`, `packet_msg_long`, `packet_msg_short`, `packet_msg_prot`, `packet_fence`, `packet_lin_dma`, `packet_arb_point`, `packet_repeat`, `packet_wait`, `packet_cb_list`, `packet_load_and_exe`, and `packet_cp_dma`.
- Additional field macros decode specialized payloads for short messages, fences, and linear DMA.

## Control Flow
A producer first writes the 64-bit header with the packet ID in the top bits, then emits the packet-specific payload struct. Consumers or validators decode the header, cast `contents[]` to the matching struct, and interpret control fields with the provided masks. Queue execution order is then shaped by packet types such as fence, wait, repeat, and DMA.

## Dependencies
The file includes `<linux/types.h>` for fixed-width little-endian types. It also depends on external code to enforce queue alignment, packet sizing, and semantic validation.

## Integration Points
- Command-buffer builders in the driver.
- Packet validators that inspect headers and control bits before submission.
- Queue-management code that emits DMA, synchronization, and message packets.

## Risks
- Flexible-array payloads and explicit casting make size calculation errors easy.
- Field packing is manual; wrong bit assembly can silently corrupt commands.
- The format is hardware-facing and versionless inside this header, so consumers need strict compatibility discipline.

## Test/Build Signals
Compile-time signals include successful struct use and packet-ID decoding. Runtime confidence comes from command-buffer validation tests, DMA/fence smoke tests, and negative tests that reject malformed packet headers or control fields.
