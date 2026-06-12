# Research: sources/linux/drivers/dma/mmp_tdma.c

## Purpose
This file implements Marvell’s two-channel audio/serial DMA engine as a cyclic slave DMA provider. It targets two hardware flavors, `MMP_AUD_TDMA` and `PXA910_SQU`, with different burst-size encodings and transfer semantics.

## Important APIs/data structures
- `struct mmp_tdma_device`: owns the two hardware channels and the exported dmaengine device.
- `struct mmp_tdma_chan`: per-channel state with one cyclic descriptor array in SRAM, transfer configuration, status, IRQ/tasklet, and position tracking.
- `struct mmp_tdma_desc`: four-word hardware descriptor containing byte count, source, destination, and next descriptor pointer.
- Main entry points: `mmp_tdma_prep_dma_cyclic`, `mmp_tdma_issue_pending`, `mmp_tdma_tx_status`, `mmp_tdma_config`, pause/resume/terminate, and channel resource alloc/free.
- Channel configuration logic is concentrated in `mmp_tdma_config_chan()` and `mmp_tdma_config_write()`.

## Control flow
- Probe determines the hardware flavor from DT match data, maps MMIO, obtains an `asram` gen_pool, decides whether interrupts are shared or per-channel, initializes exactly two channels, fills out the dmaengine device, registers it, and registers the OF DMA controller translator.
- `mmp_tdma_alloc_chan_resources()` initializes a reusable `dma_async_tx_descriptor` and requests a per-channel IRQ when one exists.
- `mmp_tdma_prep_dma_cyclic()` is the main prep path:
  - validates slave direction and controller idle state
  - checks `period_len <= TDMA_MAX_XFER_BYTES`
  - allocates descriptor memory from the SRAM pool
  - writes a circular array of hardware descriptors, each pointing to the next and the last pointing back to the first
  - optionally enables interrupts when `DMA_PREP_INTERRUPT` is set
  - stores buffer/period metadata for residue reporting
- `mmp_tdma_tx_submit()` immediately programs the descriptor base into hardware via `mmp_tdma_chan_set_desc()`.
- `mmp_tdma_issue_pending()` simply enables the channel.
- IRQ handling can be per-channel or shared. The top half clears completion and schedules the tasklet. The tasklet invokes the callback attached to the single reusable async descriptor.
- `mmp_tdma_tx_status()` reads the live position from source or destination address registers, stores it in `pos`, and reports `buf_len - pos` as residue.
- Pause/resume toggle `TDCR_CHANEN`; terminate disables the channel and interrupts.
- Remove only frees OF DMA controller registration; the rest of lifecycle cleanup relies on devm-managed resources.

## Dependencies
- Linux dmaengine core, OF DMA, genalloc/gen_pool for SRAM-backed descriptors, and platform IRQ/MMIO resources.
- DT match table distinguishes `"marvell,adma-1.0"` and `"marvell,pxa910-squ"`.
- Requires an `asram` memory pool in device tree.

## Integration points
- Registers `DMA_SLAVE` and `DMA_CYCLIC` capabilities only.
- Uses a custom OF translator `mmp_tdma_xlate()` that selects a channel by explicit channel ID.
- Supports two channels total and marks `descriptor_reuse = true`, reflecting the single cyclic descriptor object model.
- Integrates with audio/serial-style peripherals through cached `dma_slave_config`.

## Risks
- The driver is effectively cyclic-only from the implemented prep path; there is no SG or memcpy support despite generic dmaengine scaffolding.
- `mmp_tdma_tx_submit()` returns `0` instead of assigning a standard dma cookie, which is unusual and may constrain clients that expect normal cookie behavior.
- Probe uses `dmaenginem_async_device_register()` in the source, which appears to be a typo relative to the usual `dma_async_device_register()` and is a strong build-risk signal unless a compatibility macro exists elsewhere.
- Remove is minimal and does not explicitly unregister the dmaengine device, so cleanup relies on devm lifetime and may not mirror probe symmetry closely.
- Residue reporting depends on channel index heuristics in `mmp_tdma_get_pos()` and raw hardware addresses.

## Test/build signals
- Build success depends on the dmaengine registration symbol and DT/ASRAM support.
- Runtime signals include successful `asram` pool lookup and IRQ configuration.
- Important tests are cyclic audio-style transfers, callback cadence per period, residue tracking while running, and both shared-IRQ and per-channel-IRQ layouts.
