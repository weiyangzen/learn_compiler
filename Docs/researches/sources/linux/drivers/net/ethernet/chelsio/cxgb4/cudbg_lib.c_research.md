# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.c

## Purpose

This file implements the CUDBG entity collectors for the cxgb4 driver. It calculates dump entity sizes, reads adapter registers, firmware logs, memory regions, CIM/TP/SGE/PCIe/PM/MA/HMA indirect registers, logic analyzers, TID/TCAM state, VPD, mailbox logs, queue descriptors, and flash content, then writes each payload into the CUDBG output buffer with optional compression.

## Important APIs/data structures

- `cudbg_get_entity_length()` maps each `enum cudbg_dbg_entity_type` to the expected payload length using chip version, adapter parameters, memory enable registers, and helper sizing routines.
- Collector functions named `cudbg_collect_*()` fill individual CUDBG entities using the shared `struct cudbg_init`, `struct cudbg_buffer`, and `struct cudbg_error` contract.
- Buffer helpers local to this file include `cudbg_do_compression()`, `cudbg_write_and_release_buff()`, `cudbg_align_debug_buffer()`, and `cudbg_get_entity_hdr()`.
- Hardware-description helpers include `cudbg_fill_meminfo()`, `cudbg_fill_le_tcam_info()`, `cudbg_fill_qdesc_num_and_size()`, `cudbg_cim_obq_size()`, and `cudbg_dump_context_size()`.
- Static register arrays describe T5/T6 indirect register ranges for TP, SGE, PCIe, PM, MA, UP CIM, and HMA collection.

## Control flow

Each collector follows the same core flow: determine size, call `cudbg_get_buff()`, fill the temporary buffer with register/memory/firmware data, set `cudbg_err` on failures or warnings, then call `cudbg_write_and_release_buff()`. When compression is enabled, `cudbg_write_and_release_buff()` compresses the temporary buffer in `CUDBG_CHUNK_SIZE` pieces before releasing it.

Memory collection builds a `cudbg_meminfo` map from MA/TP/SGE/ULP/MPS registers, converts regions relative to selected memory types, flushes firmware cache when firmware is attached, and reads EDC/MC/HMA in chunks through the PCIe memory window. TX/RX payload ranges are skipped to avoid huge or sensitive payload dumps.

Context collection discovers egress/ingress/FLM/CNM context ranges, tries memory-window reads after firmware context flush, and falls back to firmware mailbox or backdoor context reads. TCAM collection walks MPS and LE entries, using firmware mailbox replication reads when available and direct register fallback otherwise. Queue descriptor collection snapshots NIC, control, firmware event, interrupt, PTP, ULD, and ETHOFLD rings while holding the relevant ULD or MQPRIO locks.

## Dependencies

The file depends on `t4_regs.h`, `cxgb4.h`, `cxgb4_cudbg.h`, `cudbg_if.h`, `cudbg_lib_common.h`, `cudbg_entity.h`, `cudbg_lib.h`, `cudbg_zlib.h`, and `cxgb4_tc_mqprio.h`. It relies heavily on `t4_*` hardware helper APIs, firmware mailbox commands, adapter locks, netdevice running state, SGE queue structures, chip predicates, and kernel allocation/sort/schedule primitives.

## Integration points

`cxgb4_cudbg.c` dispatches into these collectors through `struct cxgb4_collect_entity` tables. The public declarations in `cudbg_lib.h` expose collectors and sizing/helpers to orchestration code. The generated binary payloads use schemas from `cudbg_entity.h` and top-level headers from `cudbg_lib_common.h`.

## Risks

- Many collectors read live hardware state. The code mitigates some risks with firmware access, locks, idle checks, and fallback paths, but races with live traffic can still produce partial or inconsistent dumps.
- Output sizing must stay synchronized with actual writes; underestimates cause `CUDBG_STATUS_NO_MEM`, while overestimates waste dump space.
- Compression changes buffer semantics and chunk sizes, so collectors must write through the common buffer helpers.
- Several operations are chip-specific. Incorrect T4/T5/T6 branching can read invalid registers or mis-size payloads.
- Long memory reads can stall CPUs; the implementation yields periodically, but very large dumps still carry latency risk.

## Test/build signals

Build coverage comes from `cudbg_lib.o` in the cxgb4 Makefile. Runtime validation includes successful ethtool dumps for HW, MEM, and FLASH flags; entity headers with correct sizes and errors; dumps collected with and without firmware attached; compressed and uncompressed dumps; T5/T6 coverage for indirect register sets; and graceful partial-data warnings for undersized buffers or failed reads.
