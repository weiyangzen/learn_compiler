# Research: sources/linux/drivers/infiniband/hw/hfi1/sdma.h

## Purpose

This header defines the public and inline API for HFI1 Send DMA. It describes SDMA descriptor formats, engine state/events, engine and mapping structures, tx request construction helpers, descriptor mapping helpers, submission prototypes, AHG descriptor construction, engine selection, debug dumping, and lifecycle functions.

## Important APIs/Data Structures

- Descriptor limits and formats are defined by `MAX_DESC`, `MAX_SDMA_PKT_SIZE`, `SDMA_DESC0_*`, and `SDMA_DESC1_*` masks/shifts.
- AHG constants `SDMA_AHG_NO_AHG`, `SDMA_AHG_COPY`, and `SDMA_AHG_APPLY_UPDATE[123]` define hardware header generation modes.
- `enum sdma_states` and `enum sdma_events` define the engine state machine consumed by `sdma.c`.
- `struct sdma_state` stores state-machine bookkeeping, a `kref`, completion, current/previous state, current operation, and last event.
- `struct hw_sdma_desc` is the raw 128-bit descriptor ring entry.
- `struct sdma_engine` is the per-engine runtime object, including device/port back-pointers, CSR state, descriptor queue, tx ring, locks, wait lists, tasklets, work items, AHG bitmap, CPU mask, and sysfs kobject.
- `sdma_txinit()` and `sdma_txinit_ahg()` initialize `struct sdma_txreq` objects before descriptors are added.
- `sdma_txadd_page()`, `sdma_txadd_daddr()`, and `sdma_txadd_kvaddr()` append memory fragments to a tx request and handle mapping where appropriate.
- `sdma_send_txreq()` and `sdma_send_txlist()` submit completed tx requests to an engine.
- `struct sdma_map_elem` and `struct sdma_vl_map` describe the RCU-protected VL-to-engine map.
- Selection and observability APIs include `sdma_select_engine_sc()`, `sdma_select_engine_vl()`, `sdma_select_user_engine()`, `sdma_engine_get_vl()`, and seq/sysfs dump helpers.

## Control Flow

- Callers allocate an enclosing object with `struct sdma_txreq` first, initialize it with `sdma_txinit()` or `sdma_txinit_ahg()`, then add fragments until `tx->tlen` reaches zero.
- `sdma_txinit_ahg()` validates total length, initializes descriptor storage, sets the first descriptor flag, stores callback state, and either encodes an AHG copy mode or calls `_sdma_txreq_ahgadd()` for update descriptors.
- Fragment helpers map pages or kernel virtual addresses through the PCI device, record mapping type/length/address in descriptor words, optionally hold a pinning context reference, decrement `tx->tlen`, and close/pad the tx on the final fragment.
- If inline descriptor storage is exhausted, fragment helpers call `ext_coal_sdma_tx_descs()` to extend or coalesce descriptor data before continuing.
- `sdma_txclean()` calls `__sdma_txclean()` only when descriptors were built, allowing abort paths to be idempotent.
- Engine state checks use `sdma_running()` under `tail_lock`; low-level users can rely on `__sdma_running()` only with an appropriate engine lock held.
- `sdma_progress()` lets wait paths detect head progress using `head_lock` sequence counts and descriptor availability.
- Mapping structures are read under RCU by engine selection functions and replaced through `sdma_map_init()`.

## Dependencies

- The header includes Linux list, RCU list, workqueue, type, and byteorder headers.
- It includes HFI1 local headers `hfi.h`, `verbs.h`, and `sdma_txreq.h`.
- DMA mapping types, `struct page`, `dma_addr_t`, `struct iowait_work`, `struct seq_file`, and HFI1 device/QP structures must be available through included kernel and local headers.
- Inline helpers depend on functions implemented in `sdma.c`, including `ext_coal_sdma_tx_descs()`, `_pad_sdma_tx_descs()`, `__sdma_txclean()`, and `_sdma_txreq_ahgadd()`.

## Integration Points

- Verbs and PSM send paths use the tx initialization, fragment-add, and submission APIs to put packets on SDMA rings.
- `ruc.c` and RC/UC/UD builders depend on AHG constants and `sdma_build_ahg_descriptor()` for middle-packet header updates.
- Device lifecycle code calls `sdma_init()`, `sdma_start()`, `sdma_all_running()`, `sdma_exit()`, `sdma_clean()`, and freeze/unfreeze APIs.
- Sysfs code stores `struct kobject` inside `struct sdma_engine` and calls CPU-map and VL helpers declared here.
- Debugfs code consumes `sdma_seqfile_dump_sde()` and `sdma_seqfile_dump_cpu_list()`.

## Risks

- Many helpers are inline and mutate tx request internals. Callers must not reuse or submit a partially built tx after an add helper returns an error because cleanup may already have run.
- Mapping type is encoded in descriptor generation bits while the real hardware generation is later inserted by `sdma.c`; misuse outside the intended build/submit sequence can corrupt descriptors.
- `sdma_txinit_ahg()` and submit-side AHG logic depend on the values and ordering of AHG mode constants.
- `sdma_running()` contains a duplicated local declaration in the selected source (`int ret;` appears twice), which is a build risk if this source is compiled as-is.
- `make_tx_sdma_desc()` takes a pinning context reference but cleanup may run in interrupt context, so the `ctx_put` callback must be non-sleeping.
- Descriptor and packet size limits are hardware constraints. Callers must handle `-EMSGSIZE`, `-ENODATA`, `-ENOMEM`, and `-ENOSPC` without leaking enclosing tx objects.

## Test/Build Signals

- Build signal: compiling this header into multiple users should catch inline type visibility problems and the duplicated declaration noted above.
- Tx build signal: unit or integration tests should cover zero-length, oversized, dword-aligned, padded, page-mapped, single-mapped, and DMA-address fragments.
- AHG signal: build requests with copy mode and one/two/three update descriptor modes, then verify descriptor words and cleanup skip behavior.
- Mapping signal: DMA mapping failure injection should force `__sdma_txclean()` and leave `tx->num_desc == 0`.
- Runtime signal: ring pressure should exercise `sdma_progress()` and iowait sleep/wakeup paths through the submission APIs.
