# Research: sources/linux/drivers/dma/ti/k3-udma.c

## Purpose
This is the main TI K3 DMAengine driver for UDMA, BCDMA, and PKTDMA controllers. It probes SoC-specific DMA hardware, negotiates resources with TI-SCI firmware, allocates ring accelerator queues and MSI interrupts, exposes DMAengine channels for slave and memcpy use cases, builds CPPI5 TR and host descriptors, manages PSI-L pairings, handles transfer completion/teardown, and supports suspend/resume resource reallocation.

## Important APIs and Data Structures
- Core hardware model:
  - `struct udma_dev` owns the DMAengine device, MMR mappings, TI-SCI handles, ring accelerator instance, per-hardware-type resource maps, RX flush descriptors, per-channel objects, and SoC/match data.
  - `struct udma_match_data` and `struct udma_soc_data` encode hardware-family behavior such as controller type, PSIL base, burst capabilities, static-TR mask, and output-event offsets.
  - `struct udma_tchan`, `struct udma_rchan`, and `struct udma_rflow` represent reserved hardware transmit channels, receive channels, and receive flows with attached rings and runtime register bases.
- Per-client runtime:
  - `struct udma_chan` is the DMAengine-visible channel, holding `virt_dma_chan`, slave config, currently active and terminated descriptors, reserved hardware resources, IRQ numbers, teardown completion, delayed TX-drain work, and a rich `struct udma_chan_config`.
  - `struct udma_desc` is the software descriptor wrapper around one or more CPPI5 hardware descriptors or TR descriptors. It stores transfer direction, residue, metadata pointers, cyclic indices, and the flexible array of `struct udma_hwdesc`.
- Public DMAengine entry points set in `udma_probe()` include:
  - allocation/free: `udma_alloc_chan_resources()`, `bcdma_alloc_chan_resources()`, `pktdma_alloc_chan_resources()`, `udma_free_chan_resources()`
  - preparation: `udma_prep_slave_sg()`, `udma_prep_dma_cyclic()`, `udma_prep_dma_memcpy()`
  - control/status: `udma_issue_pending()`, `udma_tx_status()`, `udma_pause()`, `udma_resume()`, `udma_terminate_all()`, `udma_synchronize()`
  - OF translation/filtering: `udma_of_xlate()`, `udma_dma_filter_fn()`
- Resource and firmware configuration helpers are central:
  - `udma_get_mmrs()`
  - `setup_resources()` and the hardware-specific `udma_setup_resources()`, `bcdma_setup_resources()`, `pktdma_setup_resources()`
  - TI-SCI configuration helpers for M2M, TX, and RX channel setup
  - resource reservation helpers such as `udma_get_tchan()`, `udma_get_rchan()`, `udma_get_rflow()`, `udma_get_chan_pair()`

## Control Flow
- Probe path:
  - `udma_probe()` matches the device against `udma_of_match`, chooses SoC data either from the match entry or from `soc_device_match()`, sets a 48-bit DMA mask, maps controller MMRs, fetches TI-SCI handles/device IDs, and initializes either a shared ringacc instance or DMA-rings-only ringacc depending on controller type.
  - It configures DMAengine capabilities based on controller type, creates the core resource model with `setup_resources()`, initializes shared purge work and RX-flush descriptors, instantiates all channel objects, registers the DMAengine device, and finally registers an OF DMA controller via `of_dma_controller_register()`.
- Channel request path:
  - `udma_of_xlate()` interprets DMA specifier arguments into a `struct udma_filter_param`.
  - `__dma_request_channel()` calls `udma_dma_filter_fn()`, which binds a free virtual channel to a remote PSI-L thread, packet/TR mode, endpoint metadata, mapped-channel/default-flow rules, address-type selection, and optional triggered-BCDMA mode.
- Resource allocation path differs by hardware family:
  - `udma_alloc_chan_resources()` handles classic UDMA. It allocates descriptor pools if needed, reserves channel/ring resources based on transfer direction, configures TI-SCI channel or flow state, pairs PSI-L, requests ring IRQs and optional TR-event IRQs, and resets rings into a known-empty state.
  - `bcdma_alloc_chan_resources()` follows a similar pattern, but supports dedicated block-copy channels for mem-to-mem and a router hook for triggered transfers.
  - `pktdma_alloc_chan_resources()` is packet-only and allocates descriptor pools unconditionally after TX/RX channel setup.
- Descriptor preparation path:
  - TR-mode slave transfers use `udma_prep_slave_sg_tr()` or `udma_prep_slave_sg_triggered_tr()` to build CPPI5 type1 or type15 TR descriptors, splitting large lengths into up to two TR records per SG entry with `udma_get_tr_counters()`.
  - Packet-mode transfers use `udma_prep_slave_sg_pkt()` and allocate one host descriptor per SG entry, linking them as needed.
  - Cyclic transfers have separate TR and packet preparation helpers.
  - Memcpy uses `udma_prep_dma_memcpy()` and generates a type15 TR descriptor for mem-to-mem controllers that support it.
- Runtime execution:
  - `udma_issue_pending()` starts the next queued descriptor if the channel is not actively terminating.
  - `udma_start()` pushes descriptor DMA addresses to the appropriate ring, reprograms static TR state for PDMA endpoints when needed, and enables the TCHAN/RCHAN runtime and peer registers based on transfer direction.
  - IRQ completion splits into ring-completion handling (`udma_ring_irq_handler()`) and TR-event handling (`udma_udma_irq_handler()`).
  - Completion logic updates byte counters, handles cyclic callbacks, detects teardown completion messages, and defers TX final completion through `udma_check_tx_completion()` when peripheral drain latency means the descriptor is not actually finished at ring-pop time.
- Stop/cleanup path:
  - `udma_terminate_all()` marks the active descriptor terminated, requests teardown if the channel is running, and frees queued virtual descriptors.
  - `udma_synchronize()` waits up to one second for teardown completion, forcibly resets stuck channels, cancels delayed work, and resets rings.
  - `udma_free_chan_resources()` releases IRQs, PSI-L pairing, DMA pools, rings, and reserved hardware resources.
- Power management:
  - `udma_pm_suspend()` snapshots each in-use channel config and frees its resources.
  - `udma_pm_resume()` restores the saved configs and reallocates resources channel-by-channel.

## Dependencies
- Linux DMAengine and `virt-dma` provide the channel/descriptor framework, callback handling, and cookie accounting.
- TI platform subsystems:
  - TI-SCI UDMAP and PSI-L RM operations
  - TI SCI INTA MSI domain allocation
  - K3 ring accelerator APIs
  - K3 event-router hooks for triggered BCDMA channels
  - CPPI5 descriptor and TR builders
  - PSI-L endpoint metadata from `k3-psil-priv.h`
- Generic kernel infrastructure includes platform bus support, device tree lookup, completions, workqueues, tasklets, DMA pools, and PM callbacks.

## Integration Points
- OF DMA clients consume this driver through `of_dma_controller_register()` and `udma_of_xlate()`, using thread IDs and optional address-selection arguments in DT `dmas` cells.
- The glue layer in `k3-udma-glue.c` reuses internal logic exposed through `k3-udma-private.c`, which is included at the end of this file and exports private symbols from the same translation unit.
- TI-SCI firmware is a hard dependency for channel, flow, and resource-range programming; the driver derives Linux-visible channel availability from firmware-granted ranges.
- Ringacc is both a queue backend and an IRQ source. Completion semantics differ by hardware type: UDMA often uses ring IRQs plus TR event IRQs, while PKTDMA maps flow IRQs through MSI offsets.
- Debug integration exists via `dbg_summary_show`, which summarizes in-use channels, directions, PSI-L threads, flow IDs, and endpoint modes under `CONFIG_DEBUG_FS`.

## Risks
- This file has heavy hardware polymorphism. UDMA, BCDMA, and PKTDMA share abstractions but differ materially in ring numbering, IRQ sources, descriptor modes, and resource accounting. Regressions can be family-specific.
- Resource accounting is bitmask-driven and partially inverted in some cases, especially GP RX flows, making off-by-one and ownership bugs plausible.
- Channel completion correctness is subtle for peripheral TX. The driver explicitly polls peer byte counters because a ring completion can happen before the peer has fully drained data.
- Teardown recovery is complex. Failure to receive teardown completion triggers forced reset logic, ring resets, and state dumps, indicating hardware can become stuck.
- Descriptor construction must honor size limits such as `< 4 MiB` for packet descriptors and the `statictr_z_mask` per SoC; invalid sizes fail late in prep.
- Suspend/resume reallocation assumes channel configurations can be replayed exactly; failures in PM resume will strand client channels.

## Test/Build Signals
- The file compiles into a single platform driver module named `ti-udma` and includes `k3-udma-private.c` directly, so build health depends on both files remaining translation-unit compatible.
- Runtime signals include:
  - `dev_info()` channel inventory summaries during probe
  - explicit errors for TI-SCI config failures, resource exhaustion, invalid DT arguments, IRQ allocation failures, and teardown timeouts
  - debug summaries and runtime register dumps when channels refuse to stop
- Successful probe requires:
  - matched DT compatible
  - TI-SCI handles and device IDs
  - ringacc availability
  - TI-SCI INTA MSI domain
  - at least one channel/resource range surviving firmware filtering
- There are no dedicated tests in-tree here; functional confidence comes from successful DMAengine registration, OF controller registration, and end-to-end use by TI peripheral drivers.
