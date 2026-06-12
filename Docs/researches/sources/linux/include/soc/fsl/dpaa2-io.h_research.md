# Research: sources/linux/include/soc/fsl/dpaa2-io.h

## Purpose
Declares the DPAA2 DPIO service API for datapath portal creation, interrupt handling, notification registration, enqueue/dequeue, buffer release/acquire, store iteration, queue queries, and interrupt coalescing.

## Important APIs/Data Structures
Key structures are opaque `dpaa2_io` and `dpaa2_io_store`, `struct dpaa2_io_desc` for portal attributes and MMIO regions, and `struct dpaa2_io_notification_ctx` for FQDAN/CDAN callbacks. APIs create and shut down portals, handle IRQs, select a service by CPU, register/deregister/rearm notifications, pull FQs or channels, enqueue frames in several forms, release/acquire buffer-pool buffers, create/destroy/iterate stores, query FQ/BP counts, and configure/adapt IRQ coalescing.

## Control Flow
Platform code creates DPIO objects from descriptors. Consumers select a service portal, register notification contexts when needed, enqueue FDs to FQs or queue destinations, issue pull dequeues into stores, iterate results with `dpaa2_io_store_next()`, and rearm notifications after draining data. Buffer-pool operations release or acquire raw buffer addresses through the same service layer.

## Dependencies
Includes Linux type, cpumask, and irqreturn headers plus local `dpaa2-fd.h` and `dpaa2-global.h`. It depends on DPIO hardware portals, device lifetime management, and caller-provided DMA-safe descriptors/buffers.

## Integration Points
Used by DPAA2 Ethernet, accelerator, and management drivers as the main software portal interface. Notification contexts connect DPIO interrupts to driver callbacks and queue IDs.

## Risks
CPU affinity and `DPAA2_IO_ANY_CPU` selection affect interrupt and cache behavior. Notification users must rearm at the right time to avoid missed events. Batch enqueue APIs require matching array sizes, and buffer acquire/release counts must respect hardware limits. Stores must be destroyed after use to avoid DMA resource leaks.

## Test/Build Signals
Build signals include DPAA2 drivers compiling. Runtime signals include portal IRQs firing, successful enqueue/dequeue cycles, notification callbacks and rearm behavior, store iteration reporting last entries, accurate FQ/BP count queries, and observable coalescing changes.
