# Research: sources/linux/tools/firewire/nosy-dump.c

## Purpose

`nosy-dump.c` is the main FireWire bus snoop decoder. It reads packets from `/dev/nosy` or a saved log, optionally logs raw traffic, formats packet fields, groups request/response subactions into transactions, and invokes protocol decoders such as FCP.

## Important APIs and Data Structures

- Command-line state is controlled by libpopt options for device, view, hex, iso, cycle-start, verbosity, input, output, and version.
- `struct subaction` stores a captured packet, length, ack, and list link.
- `struct link_transaction` groups request and response subactions keyed by request node, response node, and transaction label.
- `struct packet_field` and `struct packet_info` define declarative packet decoders for FireWire tcode formats.
- `pending_transaction_list` tracks incomplete transactions until ack/response completion or bus reset.

## Control Flow

The program parses options, opens either the nosy device or an input file, installs a SIGINT handler, then loops while `run` is true. Captured packets are byte-swapped/decoded, optionally printed as packet view or accumulated in transaction view. Request packets allocate or find a transaction, append a request subaction, and complete immediately for unified write/error acks. Response packets match the pending transaction, append a response subaction, and complete on final ack. Completed transactions call `handle_transaction()`, which currently tries protocol decoders and returns after FCP decoding.

## Dependencies

The file depends on libpopt, FireWire tcode/ack constants, `nosy-user.h` from the FireWire driver include path, local list helpers, and the shared packet structs in `nosy-dump.h`.

## Integration Points

It integrates with `/dev/nosy` and the nosy driver ioctl/read ABI, with `decode_fcp()` through `protocol_decoders[]`, and with saved capture files through the input/output options. It is built by `tools/firewire/Makefile`.

## Risks

The transaction path contains several comment-only error checks and a deliberate early return after FCP decoding, so generic transaction formatting is effectively disabled. Packet decoding trusts tcode indexes and packet lengths enough to cast raw data into structs. Endian-sensitive byte and bitfield handling must match the capture format.

## Test and Build Signals

Build success requires libpopt and the FireWire driver header. Runtime signals include readable packet output for packet view, bus reset messages on zero-length records, FCP summaries for AV/C traffic, and clean exit after the first SIGINT. Hardware or saved nosy logs are needed for meaningful functional testing.
