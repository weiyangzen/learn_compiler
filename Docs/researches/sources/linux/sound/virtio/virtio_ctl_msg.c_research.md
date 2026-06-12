# Research: sources/linux/sound/virtio/virtio_ctl_msg.c

## Purpose
This file implements control virtqueue message allocation, submission, completion, cancellation, and configuration-query helpers for the VirtIO sound driver.

## Important APIs/Data Structures
`struct virtio_snd_msg` contains request and response scatterlists, pending-list linkage, completion, and refcount. Public APIs include ref/unref helpers, request/response accessors, `virtsnd_ctl_msg_alloc()`, `virtsnd_ctl_msg_send()`, `virtsnd_ctl_query_info()`, cancellation, completion, and the control queue callback.

## Control Flow
Allocation places request and response buffers after the message header and initializes a starting reference. Sending adds the request, optional output SG, response, and optional input SG to the control virtqueue under lock, queues the message on `snd->ctl_msgs`, notifies the device if needed, and either returns immediately or waits for completion. Completion removes the message from the pending list, completes waiters, and drops the queue reference. Synchronous send maps VirtIO status codes to Linux errors. Query-info builds a standard request and receives an array into caller-provided memory.

## Dependencies
It depends on Linux virtqueue/scatterlist/completion/refcount APIs, VirtIO sound UAPI status/request structures, `virtio_card.h`, and the global timeout from `virtio_card.c`.

## Integration Points
Probe-time parsers for jacks, PCM, channel maps, and controls use `virtsnd_ctl_query_info()`. ALSA control get/put/TLV operations send control messages. Remove/freeze cancel pending messages.

## Risks
Timeouts leave the device-side message potentially completing later; refcounts and pending-list cancellation must handle that safely. `nowait` callers must not expect response contents immediately. All virtqueue list changes require the control queue lock.

## Test/Build Signals
Runtime validation should include successful queries, NOT_SUPP/IO_ERR status mapping, timeout behavior, interrupted waits, async sends, cancel-all during remove/freeze, and concurrent control operations.
