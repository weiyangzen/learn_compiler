# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00dump.h

## Purpose
`rt2x00dump.h` defines the userspace-visible frame dump ABI used by rt2x00 debugfs. It describes frame dump record types and the binary header prepended to dumped hardware descriptors and 802.11 frame data.

## Important APIs/Data Structures
`enum rt2x00_dump_type` defines `DUMP_FRAME_RXDONE`, `DUMP_FRAME_TX`, `DUMP_FRAME_TXDONE`, and `DUMP_FRAME_BEACON`. `struct rt2x00dump_hdr` contains version, header/descriptor/data lengths, chip identifiers, dump type, queue/entry indices, and timestamp fields. `DUMP_HEADER_VERSION` is currently 3.

## Control Flow
`rt2x00debug_dump_frame()` allocates an skb containing `struct rt2x00dump_hdr`, the hardware descriptor, and the frame body, then queues it for the debugfs dump reader. Userspace reads records and uses length fields to locate descriptor and frame data.

## Dependencies
The header uses fixed-width endian/user ABI types such as `__le32`, `__le16`, and `__u8`. It is intended to be shared with userspace tools, so layout stability matters.

## Integration Points
The dump header integrates kernel debugfs frame capture with userspace decoders. Queue ID, entry ID, chip IDs, and dump type let userspace correlate raw frame dumps with hardware state.

## Risks
The file documents that new fields must be appended to preserve userspace compatibility. Changing field order, sizes, or version semantics can break existing dump parsers. Length fields must match actual appended data or userspace can desynchronize.

## Test/Build Signals
Build signal is inclusion by debugfs code. Runtime signals include frame dump readers seeing `DUMP_HEADER_VERSION` records with sane lengths and matching descriptor/frame payloads for RX, TX, TXDONE, and beacon events.
