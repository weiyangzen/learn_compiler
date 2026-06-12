# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/sched.h

## Purpose
This header defines cxgb4 scheduler class state and APIs used by TC offload code to rate-limit queues or ETHOFLD flow contexts.

## Important APIs/Data Structures
- `SCHED_CLS_NONE` and `FW_SCHED_CLS_NONE` represent no class in driver and firmware formats.
- `SCHED_MAX_RATE_KBPS` is the reset fallback maximum rate.
- Scheduler states distinguish active and unused entries.
- `enum sched_fw_ops` models firmware add/delete operations.
- `enum sched_bind_type` distinguishes Ethernet queue and flowc bindings.
- `struct sched_queue_entry` and `struct sched_flowc_entry` are per-bound-entity list nodes.
- `struct ch_sched_class` stores class index, params, bind type, entry list, state, and refcount.
- `struct sched_table` is the per-port flexible-array table.
- `can_sched()` and `valid_class_id()` are inline capability/argument checks.

## Control Flow
The inline checks gate public scheduler operations. `can_sched()` requires a per-port table, and `valid_class_id()` accepts either an in-range class id or the `SCHED_CLS_NONE` sentinel.

## Dependencies
It includes spinlock and atomic headers and expects `struct net_device`, `struct port_info`, `struct adapter`, `struct ch_sched_queue`, `struct ch_sched_flowc`, and `struct ch_sched_params` through cxgb4 includers.

## Integration Points
`cxgb4_tc_matchall.c` and `cxgb4_tc_mqprio.c` call the declared APIs to allocate classes and bind queues/flow contexts. Port setup stores `struct sched_table *` in `port_info`, and adapter cleanup calls `t4_cleanup_sched()`.

## Risks
`valid_class_id()` dereferences `pi->sched_tbl`; callers should check `can_sched()` before using it, as the C file does. The table size is stored as `u8`, matching current hardware class counts but constraining future expansion.

## Test/Build Signals
Build signals are successful TC scheduler users compiling against the declarations. Runtime signals include no scheduler operations when `sched_tbl` is absent, correct rejection of invalid class ids, and class table initialization with all entries unused.
