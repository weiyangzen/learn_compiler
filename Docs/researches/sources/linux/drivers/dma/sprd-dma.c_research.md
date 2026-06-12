# Research: sources/linux/drivers/dma/sprd-dma.c

## Purpose
This file implements the Spreadtrum DMA controller driver. It supports DMAengine memcpy and slave SG transfers, including optional linked-list and two-stage transfer modes, and uses `virt-dma` to queue software descriptors while programming channel-local hardware register images.

## Important APIs/Data Structures
- `struct sprd_dma_dev` owns the `dma_device`, global register base, clocks, optional IRQ, channel count, and flexible array of `struct sprd_dma_chn`.
- `struct sprd_dma_chn` embeds `virt_dma_chan` and stores channel register base, current descriptor pointer, current slave config, optional link-list configuration, device/request ID, channel mode, trigger mode, and interrupt type.
- `struct sprd_dma_desc` extends `virt_dma_desc` with one `struct sprd_dma_chn_hw` register image and a transfer direction.
- `struct sprd_dma_chn_hw` is the full software mirror of channel programming registers, including addresses, lengths, steps, link-list pointer, and control/int fields.
- DMAengine callbacks include allocation/free, memcpy/slave prepare, slave config, pause/resume, terminate, issue pending, and tx status.
- OF integration uses `of_dma_simple_xlate` plus `sprd_dma_filter_fn()`, which simply stores a caller-supplied slave/device request ID into the selected channel.

## Control Flow
- Probe sets the DMA mask, reads `dma-channels` or deprecated `#dma-channels`, allocates the device plus flexible channel array, acquires clocks, optionally requests a controller IRQ, maps the global register block, configures DMAengine callbacks/capabilities, initializes each `virt-dma` channel, enables controller clocks, enables runtime PM, registers the DMAengine device, and then registers as an OF DMA controller.
- `sprd_dma_prep_dma_memcpy()` allocates a fresh `sprd_dma_desc`, chooses a data width/step from transfer alignment, fills a simple hardware register image for transfer-request mode, and returns a prepared `virt-dma` descriptor.
- `sprd_dma_prep_slave_sg()` copies optional link-list context into the channel, decodes channel/trigger/interrupt mode flags, allocates a descriptor, optionally pre-fills per-SG link-list entries, then fills the main hardware descriptor based on the first SG element and current `dma_slave_config`.
- `sprd_dma_issue_pending()` starts work only when the channel is idle. `sprd_dma_start()` removes the next virtual descriptor from the issued list, optionally configures two-stage routing, writes the hardware register image, sets the request UID and pending bit, enables the channel, and issues a software request for software-triggered cases.
- IRQ handling walks the global interrupt status bitmap, finds each firing channel, reads the channel-specific interrupt type and request mode, clears interrupt bits, issues cyclic callbacks when a link-list is active, or completes the current descriptor and immediately starts the next queued descriptor when the configured interrupt implies whole-transfer completion.
- `sprd_dma_tx_status()` reports either queued descriptor lengths or current source/destination hardware addresses as residue, depending on whether the cookie is still queued or active.
- Free/terminate paths stop the channel via pause+disable, clear pending and UID mappings, free the active descriptor if present, release queued descriptors through `virt-dma`, and drop runtime PM.

## Dependencies
- DMAengine core plus `virt-dma.h`.
- Device-tree DMA provider support through `of_dma_simple_xlate`.
- Runtime PM and optional runtime suspend/resume hooks.
- Clock framework, MMIO access, and optional IRQ registration.
- Public Spreadtrum DMA definitions from `linux/dma/sprd-dma.h`.

## Integration Points
- Slave clients provide request IDs through OF DMA lookup; the filter stores that ID in `schan->dev_id`, which later controls UID programming and pending-bit routing.
- Slave transfer behavior is heavily influenced by `dma_slave_config` widths, bursts, source/destination addresses, and by custom flags encoding request mode, interrupt mode, channel mode, and trigger mode.
- Optional link-list context is passed in the `context` pointer to `device_prep_slave_sg`, which is atypical and specific to this driver’s extended mode.
- Runtime PM suspend/resume simply disables/enables clocks, so higher layers must ensure active work is quiesced before deep power transitions.

## Risks
- `sprd_dma_tx_status()` uses queued descriptor length fields or live source/destination addresses as “residue”; this is driver-specific and can be confusing because the active-path value looks like a position/address rather than a byte count.
- Two-stage transfers and link-list transfers are encoded through flags and optional context rather than distinct typed APIs, which makes misuse by callers easier.
- The filter function accepts any channel and only stores `dev_id`; allocation policy depends entirely on the OF/simple-xlate framework and does not reject conflicting request IDs itself.
- Probe treats the IRQ as optional for some controller variants, so completion semantics differ across deployments; no IRQ means the driver cannot autonomously report completion.
- Clock enablement for the optional `ashb_clk` does not unwind the first clock if the second enable fails, so error handling is asymmetric.

## Test/Build Signals
- Built as `module_platform_driver(sprd_dma_driver)` with runtime PM ops.
- OF match table includes `"sprd,sc9860-dma"`.
- Probe validates DMA masks, channel-count properties, clock acquisition, optional IRQ request, MMIO mapping, runtime PM, DMAengine registration, and OF DMA registration.
- Runtime diagnostics include warnings for invalid widths/steps, missing IRQs, pause timeouts, incorrect interrupt types, and controller enable failures.
