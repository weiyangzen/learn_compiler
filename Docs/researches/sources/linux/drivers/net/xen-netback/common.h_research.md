# Research: sources/linux/drivers/net/xen-netback/common.h

## Purpose
This header defines the shared data structures, constants, and function prototypes for the Xen network backend driver. It is the common contract between queue setup, xenbus connection, TX/RX paths, multicast control, zero-copy release, and hash support.

## Important APIs/data structures
Key structures include `struct pending_tx_info` for frontend TX requests and zero-copy callback state, `struct xenvif_queue` for per-queue rings, grant operations, IRQs, NAPI/kthreads, RX/TX queues, credit shaping, pending/dealloc rings, and stats, `struct xenvif` for the virtual interface, features, queues, hash state, watches, and netdev, and `struct backend_info` for xenbus state. Hash-related structures include `struct xenvif_hash`, cache entries, and cache metadata. Constants define Xen ring sizes, pending request limits, queue/IRQ name sizes, multicast limits, and hash key/mapping/tag sizes.

## Control flow
The header declares lifecycle functions for VIF allocation/free, queue init/deinit, data/control ring connection and disconnection, xenbus init/fini, NAPI scheduling, RX/TX processing, deallocation kthread, interrupt handlers, carrier state, multicast cleanup, and hash configuration. Runtime flow is implemented in companion C files listed by the Makefile.

## Dependencies
It depends on Linux netdevice, interrupt, waitqueue, SKB, debugfs, IP headers, and Xen grant table, xenbus, page, and netif interface headers.

## Integration points
`hash.c` uses the hash structs and prototypes here. `netback.c`, `rx.c`, `interface.c`, and `xenbus.c` share queue and VIF definitions. Xen frontend/backend protocols use the ring and grant structures defined through Xen headers.

## Risks
This header is high impact: queue layout, pending ring sizing, grant arrays, and callback locking assumptions must match all implementation files. Constants such as `MAX_PENDING_REQS`, `MAX_XEN_SKB_FRAGS`, and hash mapping sizes constrain guest-visible behavior. RCU and spinlock annotations around hash/cache/multicast state must match implementation locking.

## Test/build signals
Build with Xen netback enabled validates all prototypes and structure users. Runtime signals include frontend connection, queue setup, TX/RX traffic, grant map/unmap success, zero-copy callbacks, multicast controls, hash control operations, and clean xenbus disconnect/free.
