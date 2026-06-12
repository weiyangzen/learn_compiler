# Research: sources/linux/drivers/infiniband/hw/hfi1/sdma.c

## Purpose

This file implements the HFI1 Send DMA engine. It initializes per-engine descriptor rings and CSRs, maps traffic classes/VLs to engines, accepts `sdma_txreq` packets from verbs/PSM users, submits descriptors to hardware, handles interrupts and errors, cleans and completes tx requests, manages CPU-to-engine affinity maps, supports AHG allocation, and coordinates freeze/unfreeze recovery.

## Important APIs/Data Structures

- `sdma_init()`, `sdma_start()`, `sdma_all_running()`, `sdma_exit()`, and `sdma_clean()` own SDMA lifecycle and memory allocation.
- `sdma_send_txreq()` and `sdma_send_txlist()` are the submission APIs for one packet or a list of packets.
- `sdma_engine_interrupt()` and `sdma_engine_error()` are interrupt/error entry points.
- `sdma_map_init()`, `sdma_select_engine_sc()`, `sdma_select_engine_vl()`, and `sdma_select_user_engine()` map selectors, service channels, virtual lanes, and optional CPU affinity to `struct sdma_engine`.
- `sdma_set_cpu_to_sde_map()` and `sdma_get_cpu_to_sde_map()` back the sysfs CPU affinity interface for each SDMA engine.
- `__sdma_txclean()`, `ext_coal_sdma_tx_descs()`, and `_pad_sdma_tx_descs()` clean, extend, coalesce, and pad tx descriptor lists.
- `sdma_ahg_alloc()`, `sdma_ahg_free()`, and `_sdma_txreq_ahgadd()` manage Adaptive Header Generation entries and descriptors.
- `struct sdma_engine` holds ring pointers, DMA head memory, descriptor queue, tx completion ring, locks, wait lists, state, tasklets, work items, affinity mask, and kobject.
- `struct sdma_state` tracks the per-engine state machine and its reference-counted lifetime.

## Control Flow

- `sdma_init()` validates capabilities and module parameters, allocates `dd->per_sdma`, descriptor queues, tx rings, DMA head memory, pad memory, tasklets, work items, timers, and the default VL-to-engine map.
- `sdma_start()` sends `sdma_event_e10_go_hw_start` to each engine. The state machine halts and cleans hardware before moving to idle or running. `sdma_all_running()` later sends `sdma_event_e30_go_running` when link state permits transmission.
- Packet submission in `sdma_send_txreq()` verifies `tx->tlen == 0`, takes `tail_lock`, checks the engine is running, verifies descriptor availability, writes descriptors via `submit_tx()`, records the tx in `tx_ring`, increments iowait SDMA accounting, and advances the hardware tail with `sdma_update_tail()`.
- `sdma_send_txlist()` performs the same operation for batches and updates the hardware tail periodically to reduce CSR writes.
- If the ring lacks descriptors, `sdma_check_progress()` refreshes free counts and optionally queues the iowait sleep path. If the engine is not running, tx requests go to `flushlist` and are later completed with `SDMA_TXREQ_S_ABORTED`.
- Interrupt handling takes `head_lock`, refreshes descriptor count interrupts, updates counters, calls `sdma_make_progress()`, completes retired tx requests, unmaps descriptors, invokes callbacks, and wakes descriptor waiters.
- Error handling moves the engine through halt, software cleanup, hardware cleanup, and restart states. Tasklets perform hardware/software cleanup and flush in-flight tx requests in order.
- `sdma_map_init()` builds a new RCU-protected `sdma_vl_map`, optionally using per-VL engine counts, and frees old maps after a grace period.
- User CPU affinity is stored in an rhashtable keyed by CPU. `sdma_select_user_engine()` only honors it when the current task is pinned to a single CPU, preserving selector ordering.
- Freeze handling sends freeze/link-down events to all engines, waits for state transitions via `sdma_unfreeze_wq`, performs software cleanup when frozen, and restarts engines after unfreeze.

## Dependencies

- Kernel facilities include DMA mapping/coherent allocation, spinlocks, seqlocks, tasklets, workqueues, timers, wait queues, RCU, rhashtable, cpumasks, vmalloc/kvmalloc, and module parameters.
- Local headers `hfi.h`, `common.h`, `qp.h`, `sdma.h`, `iowait.h`, and `trace.h` provide device data, CSR access, QP integration, tx request definitions, wait queues, and tracepoints.
- Hardware register macros under `SEND_DMA_*`, `CCE_INT_FORCE`, and related CSR helpers define the engine programming interface.
- Verbs and PSM users depend on the txreq API exposed through `sdma.h` and callbacks in `struct sdma_txreq`.
- Sysfs/debugfs paths integrate through `sdma_get_cpu_to_sde_map()`, `sdma_set_cpu_to_sde_map()`, `sdma_engine_get_vl()`, `sdma_seqfile_dump_sde()`, and `sdma_seqfile_dump_cpu_list()`.

## Integration Points

- `ruc.c`, `rc.c`, and verbs tx request code select engines and submit packets through the SDMA APIs when HFI1 has send DMA enabled.
- Per-engine sysfs kobjects created in `sysfs.c` expose CPU affinity and VL data by calling functions implemented here.
- Link management calls `sdma_start()`, `sdma_all_running()`, `sdma_wait()`, `sdma_freeze_notify()`, `sdma_freeze()`, and `sdma_unfreeze()` around link up/down and SPC freeze events.
- Interrupt dispatch from chip-specific code calls `sdma_engine_interrupt()` or `sdma_engine_error()` with per-engine status masks.
- Debug code and seq files call `sdma_seqfile_dump_sde()` and `sdma_seqfile_dump_cpu_list()` for descriptor ring and affinity inspection.

## Risks

- Descriptor ring state is split between hardware head, software head/tail, DMA head memory, and `tx_ring`. Lock or memory-barrier mistakes can complete the wrong tx request or expose descriptors before they are fully written.
- AHG descriptor skip logic in submit and cleanup depends on numeric ordering of `SDMA_AHG_APPLY_UPDATE*` constants from `sdma.h`.
- Cleanup paths operate across tasklet, workqueue, interrupt, and caller contexts. Callback functions must not sleep, and ordering between descq flush and flushlist completion matters.
- CPU affinity map updates combine cpumasks, rhashtable entries, per-VL arrays, and per-engine masks. Partial allocation failures and cleanup must keep maps consistent.
- `sdma_map_init()` assumes valid `num_vls` and per-VL engine counts. Zero or inconsistent counts would break power-of-two sizing and engine assignment.
- The selected source includes several suspicious textual issues, such as duplicated wording in comments. Functional changes near these areas should be validated by a real kernel build rather than by inspection alone.

## Test/Build Signals

- Build signal: compile with SDMA enabled and disabled, AHG enabled and disabled, and optional `CONFIG_SDMA_VERBOSITY` or `CONFIG_HFI1_DEBUG_SDMA_ORDER` where available.
- Initialization signal: probe logs should report engine count, descriptor count, chip engine count, and successful map/rhashtable setup.
- Submission signal: verbs/PSM send traffic should retire descriptors, invoke callbacks with `SDMA_TXREQ_S_OK`, and wake iowait sleepers under ring pressure.
- Error signal: injected or hardware SDMA errors should move engines through halt/cleanup states and complete in-flight tx requests with aborted/error status.
- Mapping signal: changing VL counts and sysfs CPU affinity should affect `sdma_select_engine_*()` output and debug dumps without RCU stalls or stale pointers.
- Freeze signal: link-down/SPC freeze tests should stop submissions, clean engines, wait on `sdma_unfreeze_wq`, and resume or idle based on requested state.
