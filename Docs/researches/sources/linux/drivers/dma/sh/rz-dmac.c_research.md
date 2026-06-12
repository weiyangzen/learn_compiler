# Research: sources/linux/drivers/dma/sh/rz-dmac.c

## Purpose
This file implements the Renesas RZ DMAC driver for memcpy and slave SG DMA. It uses the `virt-dma` framework for software queueing and a ring of hardware link-mode descriptors (`rz_lmdesc`) for actual transfers, with optional ICU-based request routing on newer SoCs.

## Important APIs/Data Structures
- `struct rz_dmac` owns the DMAengine device, reset control, controller MMIO bases, channel array, module bitmap, and optional ICU linkage through `struct rz_dmac_icu`.
- `struct rz_dmac_chan` embeds `virt_dma_chan`, per-channel MMIO bases, a current descriptor pointer, free/queued/active descriptor lists, mapped peripheral addresses, current CHCFG/CHCTRL values, MID/RID state, and a circular coherent `lmdesc` buffer.
- `struct rz_dmac_desc` is the queued software transfer object. It stores `virt_dma_desc`, src/dst/len, transfer direction, type (`MEMCPY` or `SLAVE_SG`), and SG metadata for slave transfers.
- `struct rz_lmdesc` is the hardware descriptor layout written into coherent memory and consumed by the DMAC.
- DMAengine callbacks include allocation/free, memcpy/slave preparation, `rz_dmac_config`, `rz_dmac_terminate_all`, `rz_dmac_issue_pending`, `rz_dmac_tx_status`, `rz_dmac_device_synchronize`, `rz_dmac_device_pause`, and `rz_dmac_device_resume`.
- OF allocation goes through `rz_dmac_of_xlate()` and `rz_dmac_chan_filter()`, which decode one DT argument into MID/RID plus packed CHCFG timing/trigger bits.

## Control Flow
- Probe obtains match-specific `rz_dmac_info`, parses `dma-channels` and optional ICU phandle data, maps the main and optional external register blocks, optionally requests a controller-wide error IRQ, enables runtime PM, deasserts reset, probes channels, registers the OF DMA provider, configures DMAengine callbacks/capabilities, initializes common `DCTRL`, and registers the engine.
- Per-channel probe allocates a coherent ring of `DMAC_NR_LMDESC` descriptors, initializes the ring with `rz_lmdesc_setup()`, resets channel control, requests a threaded IRQ, and initializes `virt-dma` plus the free/queue/active software lists.
- `rz_dmac_prep_dma_memcpy()` and `rz_dmac_prep_slave_sg()` pull a descriptor from `ld_free`, fill software fields, move it to `ld_queue`, and return `vchan_tx_prep()`.
- `rz_dmac_issue_pending()` selects the queue head, stores it in `channel->desc`, calls `rz_dmac_xfer_desc()`, and moves the software descriptor from `ld_queue` to `ld_active`.
- `rz_dmac_xfer_desc()` dispatches to either `rz_dmac_prepare_desc_for_memcpy()` or `rz_dmac_prepare_descs_for_slave_sg()`, which write one or many `rz_lmdesc` entries, configure CHCFG/CHCTRL, program the DMA request number, then enable hardware with `rz_dmac_enable_hw()`.
- IRQ top half clears END or logs channel errors; the threaded handler completes the first active descriptor with `vchan_cookie_complete()`, returns it to `ld_free`, and immediately issues the next queued descriptor if present.
- `rz_dmac_tx_status()` calculates residue either from queued software descriptors or from live CRLA/CRTB register state plus the coherent descriptor ring, and marks paused transfers when `CHSTAT_SUS` is set.
- Free/terminate paths disable hardware, reset the `lmdesc` ring, move active/queued descriptors back to `ld_free`, release MID/RID allocations, free software descriptors, and leave coherent `lmdesc` memory to channel remove/remove-time cleanup.

## Dependencies
- DMAengine core plus `../dmaengine.h` and `../virt-dma.h`.
- DT/OF DMA provider support and optional ICU integration through `irq-renesas-rzv2h.h` / `irq-renesas-rzt2h.h`.
- Runtime PM and reset controller APIs.
- Coherent DMA allocation for hardware descriptor rings.
- `read_poll_timeout()` helpers for synchronization and pause/resume polling.
- Standard list, bitmap, spinlock, and slab utilities.

## Integration Points
- Slave clients request channels from DT with one argument that combines MID/RID and CHCFG-related bits; `rz_dmac_chan_filter()` extracts both and claims the MID/RID in `dmac->modules`.
- Newer SoCs can route request numbers through an ICU callback (`icu_register_dma_req`); older/generic variants program an external DMARS register block directly.
- `rz_dmac_config()` consumes `dma_slave_config` source/destination addresses and widths to fill SDS/DDS fields in `channel->chcfg`.
- `device_synchronize()` waits for channel disable and restores the default DMA request number, which matters when shared routing hardware is used.

## Risks
- `rz_dmac_xfer_desc()` reads `channel->desc` before fetching the next virtual descriptor; correctness depends on `issue_pending()` having already stored the matching descriptor pointer.
- `rz_dmac_chan_get_residue()` uses `list_first_entry(&channel->ld_active, ...)` without an explicit emptiness check; the function guards this indirectly but relies on callers not racing teardown in unexpected ways.
- Descriptor ownership is split between software lists and a persistent hardware ring, so bugs in `head`/`tail` management can corrupt both scheduling and residue calculation.
- Error IRQ handling mostly clears/reset channel state and logs errors; it does not attempt deep recovery of in-flight transactions beyond stopping the hardware.
- Probe/remove cleanup depends on channel-count bookkeeping and explicit coherent frees for each channel; partial-probe failures are sensitive to the loop index logic.

## Test/Build Signals
- Built as a platform driver via `module_platform_driver(rz_dmac_driver)`.
- OF matches cover `"renesas,r9a09g057-dmac"`, `"renesas,r9a09g077-dmac"`, and generic `"renesas,rz-dmac"`.
- Probe validates channel count, ICU phandle arguments, reset acquisition/deassert, runtime PM bring-up, IRQ registration, coherent descriptor allocation, OF DMA registration, and DMAengine registration.
- Runtime diagnostics include `dev_warn`/`dev_err` for DMA timeout, bad request-line state, invalid channel count, IRQ registration failure, and live channel error status.
