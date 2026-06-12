# Research: sources/linux/drivers/usb/mtu3/mtu3_qmu.h

## Purpose
This header publishes the MTU3 QMU interface to the rest of the MTU3 gadget driver. It defines ring sizing and maximum GPD buffer lengths, then declares the queue, descriptor-ring, interrupt, and lifecycle helpers implemented by `mtu3_qmu.c`.

## Important APIs and Data Structures
The constants are `MAX_GPD_NUM`, `QMU_GPD_SIZE`, `QMU_GPD_RING_SIZE`, `GPD_BUF_SIZE`, and `GPD_BUF_SIZE_EL`. Public functions cover queue control (`mtu3_qmu_start()`, `mtu3_qmu_stop()`, `mtu3_qmu_resume()`, `mtu3_qmu_flush()`), descriptor insertion and availability (`mtu3_insert_gpd()`, `mtu3_prepare_transfer()`), ring allocation (`mtu3_gpd_ring_alloc()`, `mtu3_gpd_ring_free()`), interrupt handling (`mtu3_qmu_isr()`), and pool lifecycle (`mtu3_qmu_init()`, `mtu3_qmu_exit()`).

## Control Flow
The header does not implement control flow, but it defines the call boundaries used by the MTU3 gadget path. Device initialization calls QMU pool setup, endpoint setup allocates GPD rings, request queueing inserts descriptors and starts or resumes queues, endpoint shutdown stops or flushes queues, and interrupt dispatch enters `mtu3_qmu_isr()`.

## Dependencies
The declarations depend on `struct mtu3`, `struct mtu3_ep`, and `struct mtu3_request` being visible to including code through MTU3 core headers. The size macros depend on `struct qmu_gpd` being defined before `QMU_GPD_SIZE` is used by compiled code.

## Integration Points
This header is the integration contract between endpoint/gadget management code and the QMU implementation. Its buffer-size constants also constrain how higher-level request splitting should avoid GPD length field overflow on original and extended-length hardware variants.

## Risks
The header exposes raw queue-control operations without encoding locking or endpoint-state preconditions, so callers must preserve the ordering required by hardware and request lists. Changing `MAX_GPD_NUM` or GPD sizing affects DMA pool alignment, ring wrap logic, and hardware descriptor assumptions.

## Test and Build Signals
Build coverage is signaled by all QMU users compiling with matching prototypes and the implementation's size assertion for 16-byte GPDs. Runtime signals are indirect: endpoints allocate rings of `QMU_GPD_RING_SIZE`, requests larger than `GPD_BUF_SIZE` or `GPD_BUF_SIZE_EL` are handled by caller policy, and QMU IRQ dispatch resolves to `mtu3_qmu_isr()`.
