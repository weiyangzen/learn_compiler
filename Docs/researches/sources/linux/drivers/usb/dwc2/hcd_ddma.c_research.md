# Research: sources/linux/drivers/usb/dwc2/hcd_ddma.c

## Purpose

`hcd_ddma.c` implements host-mode Descriptor DMA support for the DWC2 controller. It allocates and frees DMA descriptor lists, manages the periodic frame list, initializes descriptors for control, bulk, interrupt, and isochronous transfers, starts descriptor-DMA transfers through the host core, scans completed descriptors, updates DWC2 URB/QTD state, completes URBs, and releases host channels.

This file is active only when DWC2 host descriptor-DMA mode is enabled and supported by hardware. It complements `hcd.c`: the host core assigns channels and starts them, while this file owns the descriptor list content and descriptor-driven completion semantics.

## Important APIs and Data Structures

- `dwc2_hcd_qh_init_ddma()` initializes descriptor-DMA fields for a QH. It rejects split transfers, allocates the descriptor list and byte-count array, and for periodic endpoints allocates/enables the frame list.
- `dwc2_hcd_qh_free_ddma()` frees descriptor-DMA QH resources, releases a still-assigned channel if necessary, and disables/frees the periodic frame list when no longer needed.
- `dwc2_hcd_start_xfer_ddma()` builds descriptors and frame-list entries for the QH's assigned channel, then calls `dwc2_hc_start_transfer_ddma()` for the actual channel enable.
- `dwc2_hcd_complete_xfer_ddma()` is the descriptor-DMA completion entry used by interrupt handling. It scans descriptor status, completes URBs, releases channels, requeues unfinished QHs, and schedules more transactions.
- `dwc2_desc_list_alloc()` / `dwc2_desc_list_free()` manage per-QH descriptor memory from DMA-safe kmem caches and map/unmap it for the controller.
- `dwc2_frame_list_alloc()` / `dwc2_frame_list_free()` manage the 64-entry periodic frame list programmed into `HFLBADDR`.
- `dwc2_per_sched_enable()` / `dwc2_per_sched_disable()` toggle `HCFG.PERSCHEDENA` and frame-list length configuration.
- `dwc2_update_frame_list()` marks or clears a channel bit in every frame-list entry that should service a periodic QH and computes channel `schinfo`.
- `dwc2_init_non_isoc_dma_desc()` and `dwc2_fill_host_dma_desc()` build descriptor lists for control, bulk, and interrupt transfers.
- `dwc2_recalc_initial_desc_idx()`, `dwc2_calc_starting_frame()`, `dwc2_init_isoc_dma_desc()`, and `dwc2_fill_host_isoc_dma_desc()` choose isochronous starting frames/descriptors and activate isochronous descriptor rings.
- `dwc2_complete_non_isoc_xfer_ddma()` and `dwc2_complete_isoc_xfer_ddma()` scan completed descriptors by transfer class.

Primary structures are `struct dwc2_qh` for descriptor list pointers, descriptor indices, active descriptor counts, QTD list, and channel pointer; `struct dwc2_qtd` for control/isoc progress and descriptor counts; `struct dwc2_host_chan` for channel number, endpoint type/direction, transfer length/DMA state, schedule info, and halt status; and `struct dwc2_dma_desc` for controller-visible descriptor status and buffer address.

## Control Flow

Descriptor-DMA setup starts from QH creation in queue code, which calls `dwc2_hcd_qh_init_ddma()`. The function refuses `qh->do_split`, allocates a descriptor list sized either for high-speed isochronous or generic endpoints, maps it for DMA, allocates the parallel `n_bytes` array, and, for periodic endpoints, creates the frame list and enables periodic scheduling.

When the scheduler in `hcd.c` assigns a QH to a host channel, `dwc2_queue_transaction()` calls `dwc2_hcd_start_xfer_ddma()`. For control and bulk endpoints, it initializes non-isoc descriptors and starts the channel. For interrupt endpoints, it also updates the frame list before starting. For isochronous endpoints, it computes an initial descriptor index and skipped frames on the first transfer in a session, fills active isoc descriptors, updates the frame list, sets the channel descriptor count to the maximum ring size, and enables the channel only once for the session.

Non-isoc descriptor construction walks QTDs in `qh->qtd_list`. `dwc2_fill_host_dma_desc()` caps descriptor transfer size to hardware `HOST_DMA_NBYTES` limits, expands IN lengths to full packets, marks setup descriptors with `HOST_DMA_SUP`, stores original byte counts in `qh->n_bytes`, and advances channel DMA/remaining length. `dwc2_init_non_isoc_dma_desc()` activates descriptors, marks the final descriptor with IOC/EOL/A, records `qtd->n_desc`, and stops after control setup/data phase or descriptor-list exhaustion.

Isochronous descriptor construction uses frame-aware ring indices. `dwc2_calc_starting_frame()` skips current/near-current frames so the controller does not fetch descriptors before they are safely active. `dwc2_init_isoc_dma_desc()` fills descriptors at `host_interval` spacing, records first/last descriptor indices per QTD, increments `qh->ntd`, and sets IOC on URB-ending or list-full descriptors. Frame-list entries are updated so the hardware knows which channel services each periodic frame slot.

Completion starts at `dwc2_hcd_complete_xfer_ddma()`. Isochronous completion scans from `qh->td_first`, syncs descriptors for CPU access, updates each packet's actual length/status, completes finished URBs, decrements active descriptor counts, and either keeps the channel assigned for more isoc work or halts/releases it when the session ends or an error occurs. Non-isoc completion scans each QTD's descriptors, maps descriptor status to URB state, advances control phases, completes URBs on done/error, saves data toggles, releases the channel, unlinks the QH, and re-adds it if QTDs remain.

After release, the function calls `dwc2_hcd_select_transactions()` and `dwc2_hcd_queue_transactions()` to keep the host schedule moving.

## Dependencies

This file depends on Linux kernel DMA mapping, kmem cache, slab allocation, spinlock, USB, and I/O helpers. It includes `core.h` for register helpers, descriptor bit definitions, hardware constants, and `struct dwc2_hsotg`; it includes `hcd.h` for QH/QTD/channel structures and host APIs.

Local cross-file dependencies include `dwc2_hc_cleanup()`, `dwc2_hc_halt()`, and `dwc2_hc_start_transfer_ddma()` from `hcd.c`; `dwc2_host_complete()` from `hcd.c`; QH add/unlink and transaction selection/queueing helpers from host queue/core code; and `dwc2_hcd_save_data_toggle()` from host queue or interrupt support. It relies on `hcd.c` to have created descriptor kmem caches and to assign `qh->channel` before transfer start.

Hardware dependencies include descriptor-list DMA format fields such as `HOST_DMA_A`, `HOST_DMA_IOC`, `HOST_DMA_EOL`, `HOST_DMA_SUP`, `HOST_DMA_STS_MASK`, `HOST_DMA_STS_PKTERR`, `HOST_DMA_NBYTES`, and isochronous `HOST_DMA_ISOC_NBYTES`; periodic schedule registers and bits such as `HFLBADDR`, `HCFG_PERSCHEDENA`, and `HCFG_FRLISTEN_64`; and host frame/descriptor limits such as `FRLISTEN_64_SIZE`, `MAX_DMA_DESC_NUM_GENERIC`, and `MAX_DMA_DESC_NUM_HS_ISOC`.

## Integration Points

- `hcd.c` calls `dwc2_hcd_start_xfer_ddma()` when descriptor DMA is enabled and `dwc2_hcd_complete_xfer_ddma()` is reached from host-channel interrupt completion paths.
- QH allocation/free paths in queue code call the QH descriptor-DMA init/free functions declared in `hcd.h`.
- Periodic scheduling integrates with the controller frame list by writing channel bits into `hsotg->frame_list` and programming `HFLBADDR`.
- URB completion integrates with Linux USB through `dwc2_host_complete()`, which this file calls after translating descriptor status into DWC2 URB status and isochronous frame descriptors.
- Channel lifecycle integrates with scheduler accounting through `available_host_channels`, `non_periodic_channels`, `free_hc_list`, QH list movement, and frame-list clearing.

## Risks

- DMA direction mismatches are easy to introduce. Descriptor and frame lists are mapped for device access, then synced for CPU on completion and for device when descriptors are activated.
- `dwc2_hcd_qh_init_ddma()` rejects split transfers; callers must fall back or avoid descriptor DMA for split-dependent topologies.
- Descriptor rings use modulo arithmetic with different sizes for high-speed isochronous and generic endpoints. Incorrect index increment/decrement or frame-to-descriptor conversion can complete the wrong packet or overwrite active descriptors.
- Isochronous start-frame skipping is a race-avoidance mechanism. Reducing skipped frames or activating too many descriptors can allow hardware to service a stale descriptor first.
- Completion can call into URB callbacks, which may dequeue additional URBs. The isochronous path explicitly checks for `DWC2_HC_XFER_URB_DEQUEUE`; similar lifetime assumptions must remain conservative.
- Channel release has double-cleanup guards because disconnect and endpoint disable can race with descriptor-DMA release. Removing those guards risks corrupting free-channel lists.
- Error mapping differs by endpoint class: isochronous errors mark per-frame status, while non-isoc errors complete the whole URB. Mixing these semantics would break class drivers.

## Test and Build Signals

Build signals include compiling with descriptor-DMA support enabled, high-speed isochronous descriptor constants available, and both periodic and non-periodic endpoint paths referenced by host code. The file also depends on descriptor caches being created by `dwc2_hcd_init()`, so integration builds should include `hcd.c`.

Runtime signals include successful descriptor-DMA enumeration/control transfers, bulk transfers larger than one descriptor, interrupt transfers with periodic frame-list entries, high-speed and full-speed isochronous streams, URB dequeue during active descriptor-DMA transfers, endpoint disable while a channel is still assigned, and disconnect cleanup without double channel release. Debug traces around descriptor status, active/IOC/EOL bits, frame-list updates, and `qh->ntd` movement are the most direct validation points.
