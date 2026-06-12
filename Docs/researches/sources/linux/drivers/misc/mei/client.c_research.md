# Research: sources/linux/drivers/misc/mei/client.c

## Purpose
This file implements MEI firmware-client bookkeeping and host-client state machines for connect, disconnect, read, write, notification, flow control, queue flushing, and client DMA mapping.

## Important APIs/Data Structures
It manages `struct mei_me_client` references in the firmware client list and `struct mei_cl` host clients in the file/client list. Callback objects `struct mei_cl_cb` carry read/write/control/DMA operations through wait, control, write, and completed lists. It also manages vtags, flow-control credits, runtime PM, and client DMA buffers.

## Control Flow
Firmware clients are initialized, added, searched by UUID/client ID, and removed under `me_clients_rwsem`. Host clients are allocated, assigned host IDs in `mei_cl_link()`, and unlinked when done. Connect/disconnect enqueue HBM control callbacks, optionally send immediately if the host buffer is available, then wait for firmware replies. Reads request flow-control credits and complete via read callbacks. Writes fragment data across host buffer or DMA ring, attach extended headers for vtag/GSC, and move callbacks through write queues.

## Dependencies
It depends on HBM message helpers, runtime PM, DMA coherent allocation, waitqueues, lists, spinlocks, MEI hardware buffer helpers, and the device-wide mutex held by callers for most state transitions.

## Integration Points
`bus.c`, file operations in other MEI core files, and interrupt handlers call these APIs. DMA ring support from `dma-ring.c` is used when large writes can be transferred through DMA descriptors.

## Risks
The file has many asynchronous states: reset, power-down, blocked reads/writes, flow-control exhaustion, firmware disconnects, and DMA map/unmap handshakes. Queue flushing must avoid use-after-free while waking waiters.

## Test/Build Signals
Useful signals are successful MEI client connect/disconnect, no leaked callbacks after close/reset, correct blocking/nonblocking read/write behavior, and DMA map/unmap completion or clear protocol errors.
