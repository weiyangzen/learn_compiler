# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/event/interface/ia_css_event.h

## Purpose
This header declares the small event packing interface used by host/SP communication paths. It exposes conversion between byte payload arrays and the 32-bit software event word defined by the CSS software-event protocol.

## Important APIs/data structures
The public APIs are `ia_css_event_encode(u8 *in, u8 nr, uint32_t *out)` and `ia_css_event_decode(u32 event, uint8_t *payload)`. The header depends on `sw_event_global.h` for event-code constants and payload limits, and on `type_support.h` for fixed-width aliases.

## Control flow
Callers include this header, encode event IDs plus payload bytes before enqueueing to SP queues, and decode 32-bit event words after dequeueing from SP-to-host queues. The header itself contains no implementation logic.

## Dependencies
It depends directly on common CSS type support and the software-event macro definitions. Its implementation is in `runtime/event/src/event.c`, and higher-level queue usage is in `runtime/eventq`.

## Integration points
`ia_css_eventq_send()` uses `ia_css_event_encode()` to format host-to-SP events. `ia_css_eventq_recv()` uses `ia_css_event_decode()` for SP IRQ events.

## Risks
The API assumes callers provide a valid output pointer, a payload array large enough for decode, and a payload count compatible with the SW event protocol. Mismatched payload layout between producer and consumer will silently misinterpret fields.

## Test/build signals
Build coverage should catch missing event constants and type aliases. Runtime signals are successful event queue send/receive paths and correct decoding of special SP events such as port EOF, firmware warning, and assert events.
