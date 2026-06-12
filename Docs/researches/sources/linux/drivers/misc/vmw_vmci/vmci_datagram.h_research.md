# Research: sources/linux/drivers/misc/vmw_vmci/vmci_datagram.h

## Purpose
`vmci_datagram.h` declares internal datagram queue structures and dispatch helpers used by VMCI context, host, guest, and route code. It is the private interface between datagram handling and context/device layers.

## Important APIs/Data Structures
- `VMCI_MAX_DELAYED_DG_HOST_QUEUE_SIZE` caps in-flight delayed host datagram work.
- `struct vmci_datagram_queue_entry` is the non-paged queue node stored on per-context datagram queues, shadowing datagram size while the context spinlock is held.
- `struct vmci_datagram_snd_rcv_info` is the ioctl payload wrapper with userspace address, length, and VMCI result.
- `vmci_datagram_dispatch()` routes and dispatches a datagram according to source/destination and host/guest personality.
- `vmci_datagram_invoke_guest_handler()` invokes a local registered guest handler for inbound device datagrams.

## Control Flow
The header sets the contract for queue entries: the queue node and size are safe to inspect while holding a context lock, while the datagram pointer itself can refer to separately allocated memory. The declared dispatch APIs are called by host send ioctls, kernel clients, and guest interrupt handling after validation in their callers.

## Dependencies
It includes Linux types/list primitives and depends on `vmci_context.h`, which creates a circular conceptual relationship: contexts own datagram queues, while datagram dispatch depends on contexts for delivery.

## Integration Points
- `vmci_context.c` allocates and consumes `struct vmci_datagram_queue_entry`.
- `vmci_host.c` uses `struct vmci_datagram_snd_rcv_info` for send/receive ioctls.
- `vmci_guest.c` calls the guest-handler invocation path from interrupt-driven datagram receive.
- `vmci_datagram.c` implements the declared dispatch functions.

## Risks
- The queue entry comment documents non-paged expectations under spinlock; future changes must not place lock-sensitive metadata in pageable-only storage.
- The ioctl wrapper carries a userspace address as `u64`; callers must carefully cast through `uintptr_t` and use copy helpers.
- Header include coupling with `vmci_context.h` can amplify compile-order or circular-dependency changes.

## Test/Build Signals
- Full VMCI build catches declaration/definition drift with `vmci_datagram.c` and host ioctl code.
- Runtime datagram send/receive tests indirectly validate the queue entry and ioctl struct contracts.
