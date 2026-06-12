# Research: sources/linux/drivers/firewire/packet-header-definitions.h

## Purpose
This header defines bit masks, shifts, getters, and setters for IEEE 1394 asynchronous and isochronous packet headers in host CPU-endian `u32` form. It provides a compact API for other FireWire code to avoid open-coded header field manipulation.

## Important APIs/Data Structures
For asynchronous packets, `ASYNC_HEADER_QUADLET_COUNT` is 4 and helper functions access destination, tlabel, retry, tcode, priority, source, rcode, 48-bit offset, quadlet data, data length, and extended tcode. For isochronous packets, helper functions access data length, tag, channel, tcode, and sy fields in a single quadlet. All APIs are static inline functions operating on `u32 header[4]` or a `u32 *header`.

## Control Flow
There is no standalone control flow. Getters mask and shift fields from existing header quadlets. Setters clear the destination field and OR the masked shifted value back in. Offset handling splits or joins the 48-bit FireWire offset across async header quadlets 1 and 2.

## Dependencies
The header includes `linux/types.h`. It assumes callers provide CPU-endian packet headers; bus endian conversion is handled by surrounding code such as `ohci.c`.

## Integration Points
`ohci.c` uses these helpers to parse received async headers, construct AT DMA descriptors, route local CSR/config-ROM requests, select destination/tcode/generation behavior, and decode ISO stream fields. `packet-serdes-test.c` directly validates these helpers with KUnit test vectors.

## Risks
The header duplicates the `ASYNC_HEADER_Q1_RCODE_SHIFT` and `ASYNC_HEADER_Q1_RCODE_MASK` macro definitions, which is harmless at compile time but should be cleaned carefully if edited. Setters mask/truncate oversized values without error reporting. Callers must know whether a tcode uses quadlet data, rcode, offset, data length, or extended tcode because the same quadlets have different meanings by packet type.

## Test/Build Signals
Direct test coverage is the `firewire-packet-serdes` KUnit suite, which serializes and deserializes write/read/lock async headers and an isochronous header. Build signals are successful inclusion from OHCI code and KUnit. Runtime signals include correct FireWire transaction routing and ISO stream header construction.
