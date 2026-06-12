# Research: sources/linux/drivers/dma/ti/omap-dma.c

## Purpose
This file implements the OMAP sDMA DMAengine driver. It exposes slave, cyclic, memcpy, and interleaved DMA operations over OMAP system DMA hardware, supports both legacy OMAP1 allocation and newer IRQ/LCH-managed controllers, programs scatter/gather or linked-list transfers through DMA channel registers, reports residue, and integrates with CPU power-management notifiers on SoCs that need idle-state blocking or context save/restore.

## Important APIs and Data Structures
- Device-level state:
  - `struct omap_dmadev` owns the DMAengine device, MMIO base, register map, platform data, SoC-specific config flags, logical-channel bitmap and map, IRQ state, descriptor pool for LL type2 descriptors, and PM notifier/context-save state.
  - `struct omap_dma_config` describes hardware quirks such as register extent, read/write priority support, context-loss behavior, and logical-channel clearing requirements.
  - `struct omap_dma_context` stores global registers needed for context restore on affected SoCs.
- Per-channel state:
  - `struct omap_chan` embeds `virt_dma_chan`, points at the logical channel register window, caches the CCR template, stores slave config, running/paused/cyclic state, active descriptor, and current SG index.
  - `struct omap_desc` stores one queued transfer's direction, addressing/indexing parameters, CCR/CICR/CSDP programming, device address, whether linked-list mode is used, and a flexible array of `struct omap_sg`.
  - `struct omap_sg` models per-SG hardware programming plus optional linked-list type2 descriptor backing storage.
- Core DMAengine methods:
  - allocation/free: `omap_dma_alloc_chan_resources()`, `omap_dma_free_chan_resources()`
  - preparation: `omap_dma_prep_slave_sg()`, `omap_dma_prep_dma_cyclic()`, `omap_dma_prep_dma_memcpy()`, `omap_dma_prep_dma_interleaved()`
  - control/status: `omap_dma_issue_pending()`, `omap_dma_tx_status()`, `omap_dma_pause()`, `omap_dma_resume()`, `omap_dma_terminate_all()`, `omap_dma_synchronize()`
  - configuration/filtering: `omap_dma_slave_config()`, `omap_dma_filter_fn()`
- Probe/removal and PM-notifier helpers:
  - `omap_dma_probe()`, `omap_dma_remove()`
  - `omap_dma_busy_notifier()`, `omap_dma_context_notifier()`

## Control Flow
- Probe path:
  - `omap_dma_probe()` allocates `omap_dmadev`, maps registers, resolves either OF match data plus platform data or legacy OMAP1 platform information, initializes DMAengine capability bits and method pointers, determines request/channel counts from DT or platform defaults, allocates `lch_map`, creates one virtual DMA channel per DMA request, optionally requests the level-1 IRQ, and detects linked-list support from `CAPS_0`.
  - It then registers the DMAengine device, optionally registers an OF DMA controller via `of_dma_controller_register()`, initializes global arbitration control, and installs either a busy-check or context-save CPU PM notifier depending on SoC flags.
- Channel allocation path:
  - `omap_dma_filter_fn()` matches channels for request lines and records the selected DMA request number in `c->dma_sig`.
  - `omap_dma_alloc_chan_resources()` requests a logical channel either through legacy `omap_request_dma()` or the driver's own `omap_dma_get_lch()`, assigns the channel register window, enables the corresponding L1 interrupt bit, and seeds the cached CCR with request-line routing and errata-dependent options.
- Descriptor preparation path:
  - `omap_dma_prep_slave_sg()` converts slave SG requests into one `omap_desc`, derives element size from bus width, configures addressing mode, burst/port-window behavior, interrupt enables, and per-SG `EN/FN/EI/FI` programming, and optionally allocates type2 linked-list descriptors if the hardware supports LL1/2/3 and there are multiple SG entries.
  - `omap_dma_prep_dma_cyclic()` constructs a single-descriptor cyclic transfer with one SG entry whose frame count covers all periods; OMAP1 uses auto-init/repeat while newer hardware uses link-back-to-self semantics.
  - `omap_dma_prep_dma_memcpy()` configures a polled or interrupt-driven mem-to-mem transfer.
  - `omap_dma_prep_dma_interleaved()` supports non-slave interleaved mem-to-mem copies using double-indexing when source or destination inter-chunk gaps are requested.
- Runtime execution:
  - `omap_dma_issue_pending()` starts the next queued descriptor when the channel is idle.
  - `omap_dma_start_desc()` writes the descriptor-wide CCR/CSDP/CLNK and device-address state, then calls `omap_dma_start_sg()` to program the first SG segment and finally `omap_dma_start()` to arm interrupts and set `CCR_ENABLE`.
  - IRQ handling uses `omap_dma_irq()` to read `IRQSTATUS_L1`, map asserted bits to logical channels, acknowledge the interrupt, read/clear channel CSR, and hand completion to `omap_dma_callback()`.
  - `omap_dma_callback()` either issues a cyclic callback, completes the descriptor and starts the next one, or advances to the next SG segment when the current descriptor is not linked-list based.
- Stop/status path:
  - `omap_dma_stop()` disables interrupts, clears `CCR_ENABLE`, handles errata-specific no-idle sequencing, drains active FIFO state when buffering is enabled, and disables cyclic link chaining.
  - `omap_dma_tx_status()` calculates residue from current source/destination address registers or queued descriptor sizes, and also detects completion for polled memcpy transfers by checking whether `CCR_ENABLE` has dropped.
  - `omap_dma_pause()` only allows safe pause cases, notably cyclic transfers or device-to-memory transfers; memory-to-device pause is rejected because it can trigger abort semantics and data loss.
  - `omap_dma_resume()` restores the channel link register and restarts the active descriptor.
  - `omap_dma_terminate_all()` stops an active transfer, clears cyclic/paused state, and frees queued descriptors.

## Dependencies
- Linux DMAengine and `virt-dma` are the core framework dependencies.
- OMAP-specific dependencies include platform DMA data (`omap_system_dma_plat_info`), legacy OMAP DMA allocation APIs for OMAP1, CPU PM notifiers, and the platform register map definitions supplied through `plat->reg_map`.
- The driver depends on DT support for OF matching and OF DMA controller registration when running on DT-described systems.
- DMA pools are used for linked-list type2 descriptors when the hardware advertises LL1/2/3 support.

## Integration Points
- Peripheral drivers obtain channels via DMAengine and, on DT systems, through `of_dma_simple_xlate` plus this driver's `omap_dma_filter_fn()`.
- The driver bridges both legacy OMAP1 DMA APIs and modern DMAengine usage, which is why probe and allocation paths branch on `omap_dma_legacy()`.
- CPU PM integration is significant: some SoCs block deep idle if DMA is busy, while others save and restore the DMA controller context around cluster PM events.
- Platform data remains part of the contract even on DT systems, because `omap_dma_probe()` still requires `omap_system_dma_plat_info`.

## Risks
- The file contains extensive SoC- and errata-specific behavior. Incorrect platform flags can break stop/drain sequencing, interrupt routing, or context restore.
- Pause semantics are intentionally asymmetric. For memory-to-device traffic the driver refuses pause in most cases to avoid hardware abort/data-loss behavior documented in TI manuals.
- Residue reporting depends on reading live address registers, including an OMAP3.2/3.3 erratum workaround where some reads can transiently return zero.
- Linked-list acceleration is opportunistic: allocation failure for any type2 descriptor downgrades the entire SG transfer away from LL mode.
- Probe still depends on platform data in addition to OF match data, so integration can fail even with a correct DT node if board/platform setup is incomplete.

## Test/Build Signals
- The file registers the `omap-dma-engine` platform driver at `subsys_initcall()` time and exposes OF compatibles such as `ti,omap2420-sdma` through `ti,omap4430-sdma`.
- Runtime health signals include:
  - successful `dma_async_device_register()`
  - successful `of_dma_controller_register()` on DT systems
  - info logs for missing optional DT properties and final driver registration
  - explicit errors for invalid channels, descriptor-pool allocation failures, and failed FIFO drain during stop
- There are no dedicated tests here. Validation comes from successful channel allocation, interrupt-driven completion, correct residue updates, and PM notifier behavior on supported OMAP generations.
