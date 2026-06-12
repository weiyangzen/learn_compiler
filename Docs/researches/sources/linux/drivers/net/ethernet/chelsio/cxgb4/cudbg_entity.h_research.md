# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_entity.h

## Purpose

This header defines the binary payload layouts for individual CUDBG entities collected from Chelsio T4/T5/T6 adapters. It is the schema shared by collectors and dump consumers.

## Important APIs/data structures

- Memory and region structures include `cudbg_mem_desc`, `cudbg_region_info`, `cudbg_meminfo`, and the static `cudbg_region[]` name table.
- Queue and context schemas include `cudbg_ch_cntxt`, `cudbg_qdesc_entry`, `cudbg_qdesc_info`, and `enum cudbg_qdesc_qtype`.
- Register/logic-analyzer schemas include `ireg_field`, `ireg_buf`, `cudbg_ulprx_la`, `cudbg_tp_la`, `cudbg_cim_pif_la`, and `cudbg_ulptx_la`.
- State schemas include `cudbg_cim_qcfg`, `cudbg_rss_vf_conf`, `cudbg_pm_stats`, `cudbg_hw_sched`, `cudbg_clk_info`, `cudbg_tid_info_region_rev1`, `cudbg_mps_tcam`, `cudbg_vpd_data`, and `cudbg_pbt_tables`.
- Revision/signature constants such as `CUDBG_ENTITY_SIGNATURE`, `CUDBG_MEMINFO_REV`, `CUDBG_TID_INFO_REV`, `CUDBG_ULPTX_LA_REV`, and `CUDBG_QDESC_REV` version selected entity payloads.

## Control flow

The header has no executable control flow. Its fields determine how `cudbg_lib.c` lays out entity data: collectors allocate the exact structure size, fill hardware snapshots, and sometimes prepend `struct cudbg_ver_hdr` to versioned payloads.

## Dependencies

The definitions depend on many constants and types supplied by `cxgb4.h`, `t4_regs.h`, firmware headers, and kernel networking headers, including queue sizes, memory-region counts, MBOX length, TID/TCAM constants, and Ethernet address lengths.

## Integration points

`cudbg_lib.c` uses this header to size and populate all complex CUDBG entities. `cudbg_lib.h` also exposes inline queue descriptor fillers that write `cudbg_qdesc_entry` payloads. Dump readers must interpret the generated binary data according to these layouts.

## Risks

- Structure layout is part of a dump ABI; changing fields or constants can break post-processing tools.
- The static `cudbg_region[]` names are used for memory-region lookup by string, so spelling changes affect collector behavior.
- Flexible-array structures require collectors to allocate enough trailing space and maintain size fields accurately.
- Several constants are chip-generation-specific; using T6-only sizes on T5 or vice versa would corrupt interpretation.

## Test/build signals

Compiler coverage verifies structure references from `cudbg_lib.c`. Runtime signals include parseable CUDBG dumps, correct revision headers for versioned entities, sane memory/TID/queue counts, and postmortem tools successfully decoding payloads.
