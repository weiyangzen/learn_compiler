# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.h

## Purpose

This header declares the CUDBG collector API implemented by `cudbg_lib.c` and provides inline helpers for queue descriptor entity generation.

## Important APIs/data structures

- `cudbg_collect_*()` prototypes cover all hardware, memory, flash, queue, TCAM, register, logic analyzer, and metadata entity collectors.
- Shared helpers include `cudbg_get_entity_length()`, `cudbg_get_entity_hdr()`, `cudbg_align_debug_buffer()`, `cudbg_cim_obq_size()`, `cudbg_dump_context_size()`, `cudbg_fill_meminfo()`, `cudbg_fill_le_tcam_info()`, and `cudbg_fill_qdesc_num_and_size()`.
- Inline ULD-to-queue-type helpers map `CXGB4_TX_*` and `CXGB4_ULD_*` identifiers to `enum cudbg_qdesc_qtype`.
- Inline queue descriptor fillers copy TXQ, RXQ, and FLQ descriptor rings into `struct cudbg_qdesc_entry`.
- `cudbg_next_qdesc()` advances across a variable-size queue descriptor entry.

## Control flow

The header has no standalone control flow, but its inline helpers are used during qdesc collection. They set qtype, qid, descriptor size, descriptor count, data size, and copy ring memory into flexible-array payloads, then compute the next entry address from `sizeof(*e) + data_size`.

## Dependencies

It depends on CUDBG structures from `cudbg_entity.h`, adapter and queue structures from `cxgb4.h`, and ULD constants from cxgb4 ULD headers. The copy helpers assume valid descriptor pointers and correctly sized output buffers.

## Integration points

`cxgb4_cudbg.c` includes this header to build entity collection tables. `cudbg_lib.c` uses both the prototypes and inline qdesc helpers. Any new CUDBG entity should add its collector prototype here and a matching dispatch entry in `cxgb4_cudbg.c`.

## Risks

- Inline descriptor copy helpers do not perform bounds checks; caller-side sizing in `cudbg_collect_qdesc()` must remain correct.
- ULD queue-type mappings default to `CUDBG_QTYPE_UNKNOWN`, which can reduce dump usefulness if new ULD types are not added.
- Function prototypes must match `struct cxgb4_collect_entity.collect_cb`; mismatches break table initialization or calls.

## Test/build signals

Compilation of `cudbg_lib.c` and `cxgb4_cudbg.c` validates prototypes and inline dependencies. Runtime signals include qdesc dump entries with accurate qtype/qid/descriptor sizes and successful dispatch for each collector listed in the orchestrator tables.
