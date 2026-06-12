# Research: sources/linux/drivers/scsi/csiostor/csio_wr.c

## Purpose
`csio_wr.c` implements the `csiostor` work-request module. It allocates DMA-backed ingress, egress, and freelist queues; creates and destroys firmware queue contexts through mailbox commands; manages producer/consumer indices; processes ingress completions; refills freelists; rings SGE doorbells; and initializes SGE host/interrupt coalescing parameters.

## Important APIs/Data Structures
- Public queue APIs: `csio_wr_alloc_q()`, `csio_wr_iq_create()`, `csio_wr_eq_create()`, `csio_wr_destroy_queues()`, `csio_wr_get()`, `csio_wr_copy_to_wrp()`, `csio_wr_issue()`, `csio_wr_process_iq()`, `csio_wr_process_iq_idx()`, `csio_wr_sge_init()`, `csio_wrm_init()`, and `csio_wrm_exit()`.
- Queue objects are `struct csio_q` instances in `wrm->q_arr`, with type-specific `iq`, `eq`, or `fl` union state.
- `struct csio_wr_pair` represents a WR allocation that may split across the end and beginning of a circular egress queue.
- `struct csio_iqwr_footer` drives ingress completion parsing with response type, generation bit, payload length, and queue ID fields.
- `struct csio_sge` caches SGE control, freelist buffer sizes, timer values, interrupt counter thresholds, and freelist alignment.

## Control Flow
Initialization starts with `csio_wrm_init()`, which allocates the queue pointer array and per-queue metadata. Callers then allocate logical queues with `csio_wr_alloc_q()`. For ingress queues, optional freelist queues are allocated recursively, DMA buffers are allocated and written into the FL ring, and the IQ is initialized with generation bit 1. Egress queues reserve a status page and track credits in 64-byte units.

Firmware queue creation uses mailbox commands. `csio_wr_iq_create()` fills `csio_iq_params` based on interrupt mode, queue size, WR size, FL configuration, and port; `csio_wr_iq_create_rsp()` records firmware IQ/FL IDs, updates the interrupt map, enables SGE interrupts, and rings the FL doorbell. `csio_wr_eq_create()` does the same for offload EQs and associates them with an IQ.

Transmit-side callers reserve EQ space with `csio_wr_get()`, which reads the hardware cidx from the status page, computes credits, returns contiguous or split addresses, updates pidx/inc_idx, and records wrap/full stats. After the caller writes the WR, `csio_wr_issue()` performs a write barrier and rings the kernel doorbell with the physical EQ ID.

Receive-side processing in `csio_wr_process_iq()` walks fixed-size ingress entries while the footer generation bit matches. CPL completions are handed directly to the caller's handler. FL-buffer completions are decoded by `csio_wr_process_fl()`, which returns one or more consumed DMA buffers in `csio_fl_dma_buf`. Interrupt-forwarding completions dispatch the mapped IQ handler in INTx/MSI style paths. The function then refills low freelists, writes GTS with the cidx increment, and resets `inc_idx`.

## Dependencies
- Kernel DMA allocation, PCIe capability helpers, barriers, and memory/cache constants.
- Local hardware register definitions from `t4_values.h`, `csio_hw.h`, mailbox helpers from `csio_mb.h`, and queue/WR declarations from `csio_wr.h`.
- Firmware mailbox commands for IQ/EQ allocation/free and SGE register semantics.

## Integration Points
- SCSI and other offload paths use EQ allocation/reservation/doorbell APIs to submit firmware WRs.
- Interrupt paths use `csio_wr_process_iq()` to dispatch completions to module-specific handlers.
- Hardware initialization calls `csio_wr_sge_init()` after deciding mastership and config-source policy.
- Device reset/teardown calls `csio_wr_destroy_queues()` before `csio_wrm_exit()` frees DMA memory.

## Risks
- Queue wrap arithmetic is central to correctness; off-by-one errors can make the hardware see full queues as empty or overwrite in-flight WRs.
- `csio_wr_alloc_q()` can return early after partially allocating an IQ's FL metadata or buffers; callers must clean up through module teardown if later configuration fails.
- Ingress interrupt-forwarding uses `qid = fw_qid - fw_iq_start` and an interrupt map; bad firmware IDs can index invalid entries if not constrained upstream.
- FL buffer management depends on hardware size-register bits embedded in DMA addresses; mismatched `sreg` or alignment values will return wrong buffer lengths.
- SGE register initialization differs for master/non-master and soft/hard parameter modes, so platform-specific regressions may only appear on some adapters.

## Test/Build Signals
- Build signals include successful compilation against Chelsio register macros, mailbox helpers, and DMA APIs.
- Runtime signals include nonzero queue IDs after create, `CSIO_HWF_Q_FW_ALLOCED` lifecycle consistency, sane `n_tot_reqs/n_tot_rsps`, no unknown response-type warnings, and freelist refill counters increasing under RX load.
- Stress tests should cover EQ wrap/split WRs, stray interrupts, FL-buffer completions spanning multiple buffers, queue destroy with firmware command failure, and both MSI-X and INTx/MSI interrupt modes.
