# Research: sources/linux/drivers/net/fddi/skfp/h/sba.h

## Purpose
This header defines data structures for Synchronous Bandwidth Allocation (SBA) and always defines the End Station Support (ESS) runtime state used when ESS is enabled. Full SBA allocator structures are guarded by `SBA`, while `struct s_ess` is available for the ESS code path.

## Important APIs/Data Structures
Under `SBA`, `struct timer_cell` links timed SBA work, `struct s_sba_node_vars` stores per-node allocation/report/change state and MAC address, `struct s_sba_sessions` stores per-session payload/overhead/category/status values, and `struct s_sba` aggregates node/session pools, free-session list, timer tail, total allocation values, parsed RAF message fields, and state-machine variables.

`struct s_ess` contains ESS flags and counters: `sync_bw_available`, `local_sba_active`, `raf_act_timer_poll`, `timer_count`, `sba_reply_pend`, `sync_bw`, and `alloc_trans_id`.

## Control Flow
The header has no executable flow. With `SBA` disabled, only ESS state remains. `ess.c` updates `struct s_ess` while processing RAF messages and timer polling. A full SBA implementation would use the node/session pools and timer cells to manage allocation sessions.

## Dependencies
It includes `mbuf.h` and `sba_def.h`, and uses `struct smt_header` and `struct fddi_addr` from other SKFP headers included before or through `smc.h`.

## Integration Points
`struct s_smc` embeds `struct s_ess` when `ESS` is enabled and embeds `struct s_sba` when `SBA` is enabled. ESS RAF handling uses `sba_reply_pend` for local SBA replies and `alloc_trans_id` to validate allocation responses. MIB ESS fields in `fddimib.h` pair with this runtime state.

## Risks
The disabled-by-default full SBA path may be less exercised than ESS. `sba_reply_pend` stores only one pending local reply, so callers must drain it promptly. The ESS struct uses small `char` counters/flags for timer polling, so code assumes a short periodic cadence.

## Test/Build Signals
Build with default ESS-only support and, if available, with `SBA` enabled to validate hidden structures and prototypes. Runtime tests should cover ESS allocation retries, local SBA reply queueing, sync bandwidth state toggling, and allocation transaction ID matching.
