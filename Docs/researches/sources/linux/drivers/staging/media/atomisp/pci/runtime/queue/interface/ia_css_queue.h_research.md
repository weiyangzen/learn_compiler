# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/queue/interface/ia_css_queue.h

## Purpose
This header declares the CSS circular queue API for local queues and remote queues located in host, SP, or ISP memory.

## Important APIs/data structures
`struct ia_css_queue_local` contains local circular-buffer descriptor and element arrays. `ia_css_queue_t` is the queue handle type. Public APIs initialize local/remote queues, uninitialize, enqueue, dequeue, test empty/full, query used/free/total size, and peek by offset.

## Control flow
Callers initialize a handle with either local backing storage or a remote descriptor. They then use common enqueue/dequeue/query APIs independent of location.

## Dependencies
The header depends on platform/type support, shared queue communication definitions, and `queue_access.h` for the concrete handle layout.

## Integration points
Event queues and buffer queues use this abstraction to communicate between host and SP. `eventq.c` directly enqueues/dequeues 32-bit event words through it.

## Risks
The public header includes a private source header, exposing internals and relative include coupling. Remote queue correctness depends on target memory addresses and processor IDs being valid.

## Test/build signals
Tests should cover local queue capacity boundaries, remote SP queue operations, remote host HMM-backed operations, invalid pointers, and offset validation for peek.
