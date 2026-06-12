# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/eventq/interface/ia_css_eventq.h

## Purpose
This header declares the host-facing event queue helpers that bridge the generic queue API and the CSS software-event encoder/decoder.

## Important APIs/data structures
The public APIs are `ia_css_eventq_recv(ia_css_queue_t *eventq_handle, uint8_t *payload)` and `ia_css_eventq_send(ia_css_queue_t *eventq_handle, u8 evt_id, u8 evt_payload_0, u8 evt_payload_1, uint8_t evt_payload_2)`. `ia_css_queue_t` is supplied by `ia_css_queue.h`.

## Control flow
The declarations describe a receive path that dequeues an SP event and a send path that blocks until the event can be enqueued. Return values follow kernel-style error codes such as `-EINVAL`, `-ENODATA`, and `-ENOBUFS`.

## Dependencies
The header depends on the runtime queue interface only. Its implementation depends on `runtime/event` for software-event encoding.

## Integration points
This is the narrow integration layer for event traffic between host code and SP queues. Higher layers should use this instead of directly mixing `ia_css_queue_*` calls with event packing.

## Risks
The send declaration documents `-ENOBUFS`, while the implementation busy-waits on `-ENOBUFS`; callers expecting immediate full-queue failure may be surprised. Payload layout must match `ia_css_event_encode()` expectations.

## Test/build signals
Build coverage should verify the queue and event headers are reachable. Runtime validation should exercise empty receive queues, full send queues, and successful encode/decode through a real or mocked `ia_css_queue_t`.
