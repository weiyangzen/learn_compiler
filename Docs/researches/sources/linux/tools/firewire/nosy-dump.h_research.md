# Research: sources/linux/tools/firewire/nosy-dump.h

## Purpose

`nosy-dump.h` defines the packet and transaction data model shared by the nosy dump main program and protocol decoders.

## Important APIs and Data Structures

- `array_length()` is a local array-size macro.
- ACK helpers classify FireWire ack values: `ACK_NO_ACK`, `ACK_DONE()`, `ACK_BUSY()`, and `ACK_ERROR()`.
- `struct phy_packet` overlays PHY configuration, link-on, self-ID, and extended self-ID packet layouts.
- `struct link_packet` overlays common asynchronous packet headers plus request, response, write, read, cycle-start, and iso data shapes.
- `struct subaction` and `struct link_transaction` are the captured packet and transaction aggregation types.
- `decode_fcp(struct link_transaction *t)` is declared for the main decoder.

## Control Flow

There is no executable control flow in this header. Its union overlays let `nosy-dump.c` inspect the same captured bytes through the packet format selected by tcode and length.

## Dependencies

The header depends on `<stdint.h>` and on `struct list` being available before `struct subaction` and `struct link_transaction` are used by C files including `list.h` first.

## Integration Points

`nosy-dump.c` uses the packet overlays for field decoding and transaction assembly. `decode-fcp.c` uses `struct link_transaction` and the write-block payload layout for FCP decoding.

## Risks

C bitfield ordering, packing, and endian assumptions are central to these overlays. The flexible `data[0]` members are legacy extensions and require careful allocation/length handling in callers. Header include ordering relies on users including `list.h` first.

## Test and Build Signals

Compile success of `nosy-dump.c` and `decode-fcp.c` verifies the shared type contract. Runtime validation comes from correctly decoded PHY packets, link packet tcodes, ack handling, and FCP payload offsets from real or captured nosy traffic.
