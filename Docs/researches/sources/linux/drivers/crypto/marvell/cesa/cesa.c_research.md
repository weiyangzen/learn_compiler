# Research: sources/linux/drivers/crypto/marvell/cesa/cesa.c

## Purpose
This file is the Marvell CESA platform-driver core. It manages device probe/remove, engine queues and interrupts, SRAM and DMA-pool allocation, request scheduling, capability selection by SoC type, and crypto algorithm registration.

## Important APIs / Data Structures
- Global `cesa_dev` exposes the single active device instance.
- Queue helpers `mv_cesa_queue_req()`, `mv_cesa_rearm_engine()`, and `mv_cesa_dequeue_req_locked()` schedule crypto requests onto engines.
- IRQ path `mv_cesa_int()` processes hardware completion, advances in-progress requests, and drains completed requests.
- `mv_cesa_add_algs()` / `mv_cesa_remove_algs()` register or unregister skcipher and ahash algorithms based on capability tables.
- `mv_cesa_probe()` allocates the device, engines, SRAM, clocks, IRQs, and DMA pools, then publishes the algorithms.

## Control Flow
Probe chooses capability tables from the OF match data, allocates `mv_cesa_dev`, maps register space, creates TDMA and operation DMA pools when supported, acquires per-engine SRAM and IRQs, configures MBUS windows, clears interrupt state, sets SRAM descriptor pointers, requests threaded IRQs, initializes per-engine queues, and then registers supported algorithms. Runtime requests are enqueued on the least-loaded engine; when an engine becomes idle, `mv_cesa_rearm_engine()` starts the next request by calling the per-transform `ops->step()` callback. Interrupts repeatedly read and clear status, call either standard or TDMA processing, complete or re-step the active request, then launch queued work.

## Dependencies
- Platform-driver, OF, IRQ, clock, DMA, MBUS, SRAM/genalloc, and crypto-framework support.
- Algorithm tables and request operations defined in `cipher.c`, `hash.c`, and `tdma.c`.
- Register and structure definitions in `cesa.h`.

## Integration Points
- Registers asynchronous skcipher and ahash algorithms with the Linux crypto API.
- Selects SoC-specific capability sets for Orion, Kirkwood, Armada 370, and Armada XP-family hardware.
- Acts as the shared runtime backend for both cipher and hash implementations.

## Risks
- The driver assumes a single global CESA device; multiple-instance hardware would need different global coordination.
- Queue/interrupt logic must synchronize request ownership carefully or callbacks can run on stale requests.
- Probe is resource-heavy and mixes optional SRAM pool and ioremap paths, which increases cleanup complexity.

## Test / Build Signals
- Successful probe logs `CESA device successfully registered`.
- Useful validation covers both TDMA-capable and non-TDMA platforms, multi-engine load balancing, and clean crypto algorithm registration/unregistration.
- Interrupt-driven completion and backlog behavior are important runtime signals under stress.
