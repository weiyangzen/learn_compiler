# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sp.c

## Purpose

`bnx2x_sp.c` implements the slow-path object layer for the Broadcom/QLogic bnx2x Ethernet driver. It translates driver requests for classification filters, receive modes, multicast filters, RSS, queue lifecycle, and function lifecycle into firmware ramrods posted through `bnx2x_sp_post()`. The file also owns the local bookkeeping needed to keep asynchronous firmware completions consistent with driver-visible state.

The implementation is structured as a set of small object state machines. Each object stores firmware command buffers and callback pointers initialized for the active chip generation, so higher driver code can request MAC/VLAN, multicast, RSS, queue, or function changes through stable entry points while this file handles chip-specific ramrod formats.

## Important APIs/Data Structures

- `bnx2x_config_vlan_mac()` is the public VLAN/MAC classification entry point. It builds `struct bnx2x_exeq_elem` commands, queues them in `struct bnx2x_exe_queue_obj`, validates or optimizes them, and optionally executes or waits for firmware completion.
- `bnx2x_config_rx_mode()` configures unicast, multicast, broadcast, unmatched, and any-VLAN accept/drop behavior. E1x chips use direct TSTORM memory updates; E2 and newer use `RAMROD_CMD_ID_ETH_FILTER_RULES`.
- `bnx2x_config_mcast()` handles multicast add, delete, restore, continue, and set operations. It manages pending multicast command lists and exact or approximate registries depending on chip generation.
- `bnx2x_config_rss()` fills `struct eth_rss_update_ramrod_data` and posts `RAMROD_CMD_ID_ETH_RSS_UPDATE`; `bnx2x_get_rss_ind_table()` returns the last configured indirection table.
- `bnx2x_queue_state_change()` and `bnx2x_func_state_change()` are the queue and function state-machine entry points.
- `bnx2x_init_*_obj()` functions initialize raw objects, classification objects, multicast objects, RSS objects, credit pools, queue objects, and function objects with chip-specific callbacks.
- `struct bnx2x_raw_obj` supplies shared pending-bit helpers around a state bit in a caller-owned state word.
- `struct bnx2x_credit_pool_obj` tracks MAC/VLAN credits and optional CAM entry offsets with atomic counters and a bit-vector mirror.

## Control Flow

The execution queue path starts with `bnx2x_exe_queue_init()`, which wires owner callbacks for validation, removal, optimization, execution, and lookup. `bnx2x_exe_queue_add()` optionally optimizes a new command against queued opposite commands, validates it against the registry and credit pools, then appends it to `exe_queue`. `bnx2x_exe_queue_step()` moves a bounded command chunk to `pending_comp`, calls the owner `execute()` callback, and either waits for completion, clears immediately, or restores commands on error.

For VLAN/MAC commands, `bnx2x_config_vlan_mac()` adds a command unless `RAMROD_CONT` is set, then executes when `RAMROD_EXEC`, `RAMROD_COMP_WAIT`, or continuation is requested. `bnx2x_execute_vlan_mac()` sets the raw pending bit, updates the software registry, fills chip-specific ramrod data through `set_one_rule()`, posts the ramrod, and removes deleted or moved registry entries. Completion enters `bnx2x_complete_vlan_mac()`, which clears `pending_comp` and the raw pending state, then optionally runs the next queued chunk when `RAMROD_CONT` is set.

The multicast path validates counters first, enqueues commands when a ramrod is already pending or the requested work exceeds command capacity, sets the raw pending state, and calls the chip-specific setup routine. E2 handling can aggregate pending commands into one ramrod up to `max_cmd_len`; E1 handles exact MAC lists one command at a time; E1H writes the approximate multicast filter directly to internal memory.

Queue state changes run `check_transition()`, set a command-specific pending bit, and either complete immediately for driver-only cleanup or post a command-specific ramrod. Completion verifies the expected bit, copies `next_state` to `state`, updates TX-only queue counts, and clears pending. Function state changes use a similar pattern but serialize through `one_pending_mutex` and optionally retry `-EBUSY` transitions when `RAMROD_RETRY` is set.

## Dependencies

- Internal bnx2x headers provide chip predicates, register constants, ramrod IDs, queue/context helpers, debug macros, DMA helpers, and `bnx2x_sp_post()`.
- Linux networking and kernel primitives provide `netdevice`, Ethernet address helpers, CRC32/CRC32C, atomics, lists, spinlocks, mutexes, sleep/wait helpers, endian conversion, and memory barriers.
- Firmware-facing data structures such as `eth_classify_rules_ramrod_data`, `mac_configuration_cmd`, `eth_multicast_rules_ramrod_data`, `eth_rss_update_ramrod_data`, `client_init_ramrod_data`, and `function_start_data` are filled here but defined outside this file.
- Hardware interaction depends on register writes such as `REG_WR()`, `REG_WR_DMAE()`, `__storm_memset_struct()`, and slow-path queue posting through the SPQ.

## Integration Points

- Event-ring completion code outside this file is expected to call object `complete()` or `complete_cmd()` callbacks with the command echoed by firmware. The state machines assume those callbacks clear pending bits after firmware acknowledges a ramrod.
- Higher driver setup paths allocate DMA-backed `rdata` buffers and pass them into the object initializers. This file reuses those buffers for command-specific firmware payloads.
- Queue setup integrates with host coalescing and context validation through `bnx2x_update_coalesce_sb_index()` and `bnx2x_set_ctx_validation()`.
- Function initialization and reset integrate with MCP load/unload phases through `struct bnx2x_func_sp_drv_ops`; this file sequences common-chip, common-path, port, and function operations by load/reset phase.
- Classification and multicast paths integrate with multi-function and AFEX behavior by programming LLH/NIG entries, function IDs, client IDs, engine IDs, and AFEX-specific ramrods.

## Risks

- Pending-bit and registry ordering are fragile. VLAN/MAC execution updates registries before posting firmware and relies on error and completion paths to restore or clear state consistently.
- The custom VLAN/MAC read/write locking uses the execution queue spinlock plus reader counters and deferred execution flags. Incorrect lock use can postpone commands indefinitely or mutate the registry while it is being copied.
- Credit and CAM-offset handling must match validation, optimization, deletion, and move semantics. A missed put/get can leak credits or permit overcommit.
- Chip-generation branches use different firmware formats and sometimes different semantics. E1, E1H, and E2 multicast handling are especially different, with exact MAC lists, direct approximate table writes, and ramrod aggregation respectively.
- `RAMROD_DRV_CLR_ONLY`, `RAMROD_COMP_WAIT`, `RAMROD_CONT`, and `RAMROD_RETRY` alter normal asynchronous behavior. Calling them from the wrong context can produce timeouts or deadlocks; the header explicitly warns against retrying from completion context.
- State-machine completion validates against pending bits, but failed or missing firmware completions leave callers waiting in `bnx2x_state_wait()` until timeout.

## Test/Build Signals

- Build signals include successful compilation of this driver file with the firmware HSI structures and ramrod IDs used by all fill routines.
- Runtime queue/function signals are legal transitions through `bnx2x_queue_state_change()` and `bnx2x_func_state_change()` returning `0` when waited, positive pending status for asynchronous commands, and negative errno for invalid transitions or post failures.
- Classification signals include expected `BNX2X_FILTER_*_PENDING` bits being set before ramrod post and cleared by completion, plus stable registry contents after add, delete, move, restore, and delete-all flows.
- Multicast signals include bounded `total_pending_num`, correct scheduled-state clearing, and registry size convergence after pending E2 set/add/delete/restore commands are drained.
- RSS signals include successful posting of `RAMROD_CMD_ID_ETH_RSS_UPDATE`, preservation of the last indirection table, and pending-bit clearing when completion arrives.
- Timeout messages from `bnx2x_state_wait()` and "Bad MC reply" errors from queue/function completion are strong indicators of firmware echo mismatch, missed completion handling, or state-machine misuse.
