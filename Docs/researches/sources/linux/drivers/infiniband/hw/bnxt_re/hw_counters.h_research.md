# Research: sources/linux/drivers/infiniband/hw/bnxt_re/hw_counters.h

## Purpose
`hw_counters.h` defines the counter namespace and statistics containers for `bnxt_re`, plus the RDMA hardware stats callbacks exported by `hw_counters.c`.

## Important APIs/Data Structures
- `enum bnxt_re_hw_stats` enumerates basic packet counters, RoCE transport errors, responder/requester errors, derived CQE error counters, extended per-op counters, CNP/ECN counters, and `BNXT_RE_NUM_EXT_COUNTERS`.
- `BNXT_RE_NUM_STD_COUNTERS` marks the standard subset ending at `BNXT_RE_OUT_OF_SEQ_ERR`.
- `struct bnxt_re_db_pacing_stats` records doorbell pacing reschedule, completion, and alert counts.
- `struct bnxt_re_res_cntrs` tracks active resource counts and high-water marks for QP, RC QP, UD QP, CQ, SRQ, MR, MW, AH, PD, and CQ resize count.
- `struct bnxt_re_rstat` stores firmware RoCE error and extended stat snapshots.
- `struct bnxt_re_stats` aggregates runtime stats used by the device object.
- `bnxt_re_ib_alloc_hw_port_stats()` and `bnxt_re_ib_get_hw_stats()` are declared for RDMA-core integration.

## Control Flow
There is no executable flow. The enum ordering drives descriptor table indexing and `stats->value[]` assignments in `hw_counters.c`.

## Dependencies
The declarations rely on qplib statistics structures and RDMA core `struct rdma_hw_stats`/`struct ib_device` types being visible through include context. `bnxt_re.h` includes this header so every `struct bnxt_re_dev` contains the stats aggregate.

## Integration Points
Verbs code updates resource counters and watermarks when resources are allocated, resized, or destroyed. Debugfs reads those resource and pacing counters. RDMA hardware stats code maps the enum to named user-visible counters.

## Risks
- Enum order must remain synchronized with `bnxt_re_stat_descs[]` and copy logic.
- Adding a counter without updating descriptor names or copy paths creates unnamed or stale user-visible values.
- Resource counters are atomic, but watermarks are plain `u64` updates and may be approximate under concurrency.

## Test/Build Signals
Compile-time failures catch missing qplib stats types. Runtime validation should verify that the number of allocated stats equals the intended enum subset for each chip generation and that resource watermarks move as PD/QP/CQ/SRQ/MR/MW/AH objects are exercised.
