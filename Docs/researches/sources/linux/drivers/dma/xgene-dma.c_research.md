# Research: sources/linux/drivers/dma/xgene-dma.c

## Purpose
This file implements the AppliedMicro X-Gene SoC DMA engine for RAID/XOR style offload. It initializes the DMA block and ring manager, allocates coherent TX/RX descriptor rings per channel, exposes XOR and optional PQ capabilities through DMAengine, and manages descriptor submission/completion with tasklets and hardware completion rings.

## Important APIs/data structures
- `struct xgene_dma_desc_hw`: 32-byte hardware descriptor, doubled to 64 bytes for some XOR/PQ operations.
- `struct xgene_dma_ring`: ring-manager object describing owner, IDs, slot count, coherent descriptor memory, and command registers.
- `struct xgene_dma_desc_sw`: software descriptor containing one or two hardware descriptors, async-tx metadata, and queue links.
- `struct xgene_dma_chan`: per-channel state with pending/running/completed software descriptor lists, descriptor pool, tasklet, and TX/RX ring pair.
- `struct xgene_dma`: top-level device with MMIO bases, clock, IRQs, four `dma_device` objects, and four channel objects.
- Core APIs: `xgene_dma_prep_xor`, `xgene_dma_prep_pq`, `xgene_dma_issue_pending`, `xgene_dma_cleanup_descriptors`, ring setup/teardown helpers, and DMAengine registration helpers.

## Control flow
Probe allocates the device, acquires and enables resources, takes DMA and ring memories out of shutdown, sets a 42-bit coherent DMA mask, initializes software channel metadata, creates RX/TX rings for each channel, requests the error IRQ plus one completion IRQ per channel, enables the DMA hardware, and registers one DMAengine device per hardware channel. Client prep functions allocate software descriptors from a DMA pool and encode XOR/PQ operations into 32-byte or 64-byte hardware descriptors. `xgene_dma_tx_submit()` assigns a cookie and appends the entire prepared transaction list to `ld_pending`. `xgene_dma_issue_pending()` pushes pending descriptors into the TX ring until `max_outstanding` is reached. Hardware completion arrives through per-channel RX ring IRQs; the ISR disables the IRQ and schedules `xgene_dma_tasklet_cb()`, which drains completed RX descriptors, logs per-descriptor errors, updates pending counts, starts more queued work, runs callbacks/dependencies, and either frees ACKed descriptors or parks them in `ld_completed`.

## Dependencies
- DMAengine async-tx helpers from `dmaengine.h`.
- Coherent DMA allocation, DMA pools, IRQ/tasklet infrastructure, ACPI/OF platform matching, and clock management.
- Hardware feature gating via efuse register access to decide whether PQ is available.

## Integration points
- Registers up to four separate `dma_device` instances, one per hardware channel, each with its own capability mask.
- Exposes `DMA_XOR` and optionally `DMA_PQ`; channel 0 and channel 1 capabilities are intentionally asymmetric due to hardware design and errata.
- Supports both ACPI (`APMC0D43`) and DT (`apm,xgene-storm-dma`) discovery.

## Risks
- The file documents no PM support, so suspend/resume safety is outside its scope.
- Capability exposure is constrained by efuse state and a hardware hang erratum; using XOR and PQ concurrently on certain channels is intentionally restricted.
- The error path in `xgene_dma_request_irqs()` appears to free `pdma->chan[i]` inside a `for (j = 0; j < i; j++)` loop rather than `pdma->chan[j]`, which is a cleanup bug risk.
- Descriptor completion treats many errors as logged diagnostics plus cleanup rather than surfacing rich status to clients.

## Test/build signals
- Build signal: platform driver with both ACPI and OF match tables plus module version metadata.
- Runtime signal: probe validates memory windows, IRQs, DMA mask, clock enable, and ring-manager readiness, and prints hardware revision data when initialization succeeds.
- Functional signal: working operation requires ring head movement, RX empty-signature replacement, IRQ disable/tasklet cleanup/re-enable sequencing, and capability logs showing which channels advertise XOR and PQ.
