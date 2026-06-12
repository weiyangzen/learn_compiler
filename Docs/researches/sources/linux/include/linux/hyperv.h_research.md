# Research: sources/linux/include/linux/hyperv.h

## Purpose
This header defines the Linux Hyper-V VMBus and integration-component interface. It includes wire-format packet structures, GPADL memory descriptors, ring buffer layout and helpers, channel offer/open/close messages, channel and device objects, VMBus driver registration, packet send/receive APIs, utility service messages, Hyper-V device GUIDs, PCI config block operations, and Hyper-V page frame helpers.

## Important APIs/Data Structures
GPADL types and descriptors include `enum hv_gpadl_type`, `struct hv_page_buffer`, `struct hv_multipage_buffer`, and `struct hv_mpb_array`. `struct hv_ring_buffer` and `struct hv_ring_buffer_info` define shared ring state and local synchronization. VMBus wire messages include `struct vmbus_channel_offer_channel`, open/close/gpadl/version/modify messages, and packet descriptors such as `struct vmpacket_descriptor` and GPA-direct packet wrappers. `struct vmbus_channel` is the central channel state object, holding offer data, ring buffers, callbacks, subchannel state, request IDs, sysfs/debug fields, and confidential-computing flags. `struct hv_driver` and `struct hv_device` connect VMBus to the driver core.

## Control Flow
VMBus negotiation starts with version/contact messages, then offers create `vmbus_channel` objects. A driver opens a channel with `vmbus_open()` or ring-specific helpers, establishing GPADLs for ring buffers. Data moves through `vmbus_sendpacket*()` and `vmbus_recvpacket*()`, while callback mode controls whether packets are processed batched, directly in softirq, or in ISR context. Ring helpers calculate read/write availability from shared indices and use memory barriers when masking/unmasking host interrupts. Request IDs are allocated under `requestor.req_lock` and matched back to guest addresses.

## Dependencies
The header depends on Hyper-V UAPI definitions, `hyperv/hvhdk.h`, driver core, DMA/scatterlist, timers, completions, interrupts, reciprocal division, GUIDs, PCI types for config blocks, and architecture page definitions. A small `__x86_64__` branch controls the Windows epoch constant literal type.

## Integration Points
It integrates with synthetic storage, network, input, framebuffer, PCI, hvsock, time sync, heartbeat, KVP, shutdown, VSS, file copy, dynamic memory, and other VMBus drivers. It also touches sysfs/debugfs channel state, confidential-channel memory encryption handling, SR-IOV PF/VF config block exchange, and hypervisor signaling.

## Risks
Many structures are packed wire ABI; field reordering or size changes break host communication. Ring-buffer index handling requires correct barriers and interrupt masking to avoid lost wakeups or stale packet reads. GPADL construction differs for normal buffers versus rings, especially when guest `PAGE_SIZE` exceeds Hyper-V page size. Channel rescind, subchannel workqueues, request ID reuse, and callback context rules are concurrency-sensitive. Confidential ring/external-memory flags must be honored in isolated guests.

## Test/Build Signals
Build Hyper-V drivers across architectures and page sizes, especially 4K versus larger pages. Runtime signals include VMBus version negotiation, channel open/close, GPADL establish/teardown, packet send/receive, subchannel creation/rescind, ring debug info, hvsock offers, utility IC negotiation, PCI block read/write/invalidate, and confidential-channel operation.
