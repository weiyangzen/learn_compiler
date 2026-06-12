# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_sp.h

## Purpose

`qplib_sp.h` is the public slow-path interface for bnxt_re qplib operations. It defines the data structures exchanged between upper RDMA driver layers and `qplib_sp.c`, including device capabilities, PD/GID/AH/MRW objects, fast-register page lists, RoCE statistics, extended statistics, and congestion-control parameters. It also declares the slow-path functions for querying/configuring firmware resources and managing SGIDs, AHs, memory registration, statistics, congestion control, context reads, and RoCE mirror flow state.

## Important APIs and Data Structures

- `struct bnxt_qplib_dev_attr` holds firmware version, maximum counts and limits for SGIDs, MRW, QP, CQ, MR, PD, MW, raw Ethernet QP, AH, SRQ, pkey, inline data, L2 doorbell space, TQM allocation requests, atomic support, capability flags, DPI count, and rate-limit range.
- `struct bnxt_qplib_pd`, `struct bnxt_qplib_gid`, and `struct bnxt_qplib_gid_info` provide compact identifiers for protection domains and GID table entries.
- `struct bnxt_qplib_ah` describes an address handle: destination GID/MAC, PD, AH ID, SGID indexes, traffic class, flow label, hop limit, service level, VLAN ID, and network type.
- `struct bnxt_qplib_mrw` describes memory regions/windows: PD, type, access flags, lkey/rkey, virtual address, total size, page count, flags, firmware handle, and PBL-backed HWQ.
- `struct bnxt_qplib_frpl` wraps a fast-register page-list HWQ and max page pointer count.
- `struct bnxt_qplib_roce_stats` and `struct bnxt_qplib_ext_stat` enumerate base and extended RoCE counters copied from firmware side buffers.
- `struct bnxt_qplib_cc_param_ext` and `struct bnxt_qplib_cc_param` model base and gen1 extended congestion-control knobs, including masks, rate thresholds, ECN/DSCP/TOS fields, RTT/phase settings, quota periods, congestion thresholds, and link-rate derived values.
- Function declarations expose SGID management, device attribute query, function resource programming, AH lifecycle, MRW lifecycle, fast-register page-list lifecycle, stats queries, CC modify/query, context read, version query, and mirror flow create/destroy.

## Control Flow

This header has no executable flow beyond declarations, but it defines the object contract followed by slow-path operations. Upper layers fill the relevant qplib object, call the declared function, and expect the implementation to update IDs, keys, limits, or statistics fields. For example, AH creation consumes `bnxt_qplib_ah` input fields and returns `ah->id`; MRW allocation returns either `lkey` or `rkey`; MR registration may update lkey/rkey in unified mode; device queries fill `bnxt_qplib_dev_attr`; congestion-control query fills nested base and extended parameter structures.

## Dependencies

The header includes `<rdma/bnxt_re-abi.h>` and references resource-layer types from `qplib_res.h`, such as `struct bnxt_qplib_res`, `struct bnxt_qplib_sgid_tbl`, `struct bnxt_qplib_rcfw`, and `struct bnxt_qplib_hwq`. It uses kernel integer types, `struct ib_umem`, and firmware-derived constants such as `MAX_TQM_ALLOC_REQ`. It also relies on access-mask definitions being interpreted consistently by `qplib_sp.c` and firmware HSI request formats.

## Integration Points

This is the interface between the qplib slow-path implementation and other bnxt_re modules. Resource initialization code provides `bnxt_qplib_res`, `bnxt_qplib_rcfw`, and table state. Verbs-facing code can use these declarations to allocate keys, register memory, manage address handles, install SGIDs, read statistics, and configure congestion control. The structures intentionally separate software-visible qplib state from firmware HSI structures, allowing `qplib_sp.c` to handle endian conversion and opcode-specific request packing.

## Risks

- The header exposes many firmware-derived limits and flags as simple fields; callers must know which fields are valid only after `bnxt_qplib_get_dev_attr()` or feature checks.
- Access flags have a qplib-local mask (`BNXT_QPLIB_MR_ACCESS_MASK`) plus special high-bit marker (`BNXT_QPLIB_FR_PMR`); mixing local access bits with firmware MRW type values incorrectly can produce invalid key operations.
- `bnxt_qplib_cc_param_ext` is large and mask-driven. Callers must set `ext_mask` and base `mask` consistently or firmware may ignore intended changes.
- Stats structures are manually kept in sync with firmware side-buffer layouts in `qplib_sp.c`; field additions in firmware HSI need corresponding updates here and in the implementation.
- Some declarations, such as `bnxt_qplib_update_sgid()` and `bnxt_qplib_alloc_fast_reg_mr()`, are not implemented in the listed `qplib_sp.c`, so their definitions must come from other source files not covered by this work item.

## Test and Build Signals

Build signals include successful inclusion by slow-path implementation and upper RDMA modules without incomplete-type or constant-order issues. ABI-sensitive signals include matching `MAX_TQM_ALLOC_REQ` sizing with resource/TQM structures, correct struct field sizes for firmware-derived values, and successful compile of all function users. Runtime signals include populated device attributes, valid AH IDs, successful key allocation/registration, nonzero statistics where expected, and congestion-control round-trip behavior consistent with firmware capability flags.
