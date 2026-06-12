# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_mr.h

## Purpose
`trace_mr.h` declares RDMAVT memory-region and SGE trace events used to inspect MR page segmentation, SGE construction, and MR scatterlist mapping.

## Important APIs/Data Structures
The file defines `rvt_mr_template` for MR segment events, `rvt_sge_template` for SGE events, and the standalone `rvt_map_mr_sg` event. Event names include `rvt_mr_page_seg`, `rvt_mr_fmr_seg`, `rvt_mr_user_seg`, `rvt_sge_adjacent`, `rvt_sge_new`, and `rvt_map_mr_sg`. Fields include lkey, IOVA, user base, MR length, virtual address, page pointer, segment indexes, SGE lengths, user/kernel PD flag, scatterlist count, and offset.

## Control Flow
This is trace declarative code. MR and SGE helper code emits generated trace calls when building memory maps or coalescing SGEs. `DEFINE_EVENT` shares templates for similar event shapes.

## Dependencies
It depends on Linux tracepoint infrastructure, RDMA verbs, `rdma_vt.h`, `rdmavt_mr.h`, local `mr.h`, shared device trace macros, `virt_to_page`, endian/format helpers, and conversion helpers such as `ib_to_rvt`, `to_imr`, and `ibpd_to_rvtpd`.

## Integration Points
The MR implementation uses these tracepoints to make lkey/page mapping behavior observable. The event system is `rvt_mr`, instantiated through `trace.c`.

## Risks
The tracepoints dereference MR, PD, and SGE pointers, so callers must only trace fully initialized objects. The `rvt_sge_template` assigns `n` from `sge->m`, which looks suspicious if `sge->n` is intended; consumers should validate trace meaning against the implementation before relying on it.

## Test/Build Signals
Build success validates trace declarations. Runtime signals include events during user MR registration, fast MR mapping, SGE validation, and `map_mr_sg` operations.
