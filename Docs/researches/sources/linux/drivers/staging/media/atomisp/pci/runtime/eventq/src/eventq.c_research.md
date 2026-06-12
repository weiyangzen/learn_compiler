# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/eventq/src/eventq.c

## Purpose
This file implements host/SP event queue transfer: receive dequeues a 32-bit SP event and decodes it, while send encodes an event tuple and enqueues it to the target queue.

## Important APIs/data structures
`ia_css_eventq_recv()` uses `ia_css_queue_dequeue()` and `ia_css_event_decode()`. `ia_css_eventq_send()` builds a four-byte `tmp` payload, calls `ia_css_event_encode(tmp, 4, &sw_event)`, and enqueues via `ia_css_queue_enqueue()`.

## Control flow
Receive attempts one dequeue and decodes only on success. Send loops indefinitely while enqueue returns `-ENOBUFS`, sleeping with `udelay(1)` between retries, and exits on success or any non-buffer error.

## Dependencies
It depends on `ia_css_queue.h`, `ia_css_event.h`, CSS type definitions, assertion support, and kernel-style error constants. It uses the lower-level queue implementation for local or remote queue access.

## Integration points
The file is used by host code that sends SP software events such as pipeline start/stop and receives IRQ event payloads from SP-owned event queues.

## Risks
The send path can busy-wait forever if the SP never drains the queue. It does not check the return value from `ia_css_event_encode()` because it always passes four payload bytes. Receive trusts the caller-provided payload buffer.

## Test/build signals
Tests should cover successful queue send/receive, empty receive returning the queue error, and full queue retry behavior. Build errors will surface if queue or event symbols drift.
