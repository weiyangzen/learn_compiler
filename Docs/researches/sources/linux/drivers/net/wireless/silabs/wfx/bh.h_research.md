# Research: sources/linux/drivers/net/wireless/silabs/wfx/bh.h

## Purpose
`bh.h` declares the WFX bottom-half state structure and its public scheduling API.

## Important APIs/Data Structures
`struct wfx_hif` contains the BH `work_struct`, `ctrl_ready` completion, `tx_buffers_empty` waitqueue, atomic control register, RX/TX sequence counters, and count of firmware input buffers currently used. Public functions register/unregister the BH and request RX, TX, or polling.

## Control Flow
The header supports initialization from probe, queueing from transport IRQs or TX paths, and cleanup during release. The waitqueue is used by flushing code to wait for firmware buffer drain.

## Dependencies
It includes kernel atomic, waitqueue, completion, and workqueue headers and forward-declares `struct wfx_dev`.

## Integration Points
The structure is embedded in `struct wfx_dev` and is consumed by bus drivers, `bh.c`, queue flushing, HIF command sending, and probe/release code.

## Risks
Fields are shared across workqueue, IRQ, and command contexts. Any change to synchronization semantics can break TX buffer draining, device wake timing, or RX dispatch.

## Test/Build Signals
Signals include successful builds of all WFX objects, no lockdep or workqueue warnings under traffic, and clean shutdown with `flush_work()` completing.
