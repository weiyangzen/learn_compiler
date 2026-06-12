# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_offload.c

## Purpose

This file implements the Chelsio T3 offload framework: registration of upper-layer clients, activation of per-adapter offload state, TID/STID/ATID table management, CPL opcode dispatch, neighbour/redirect integration, offload control requests, and adapter offload-device registration.

## Important APIs and Data Structures

- Global state includes `client_list`, `ofld_dev_list`, `cxgb3_db_lock`, `adapter_list`, and `adapter_list_lock`.
- Client lifecycle APIs: `cxgb3_register_client()`, `cxgb3_unregister_client()`, `cxgb3_add_clients()`, `cxgb3_remove_clients()`, and `cxgb3_event_notify()`.
- Offload lifecycle APIs: `cxgb3_adapter_ofld()`, `cxgb3_adapter_unofld()`, `cxgb3_offload_activate()`, `cxgb3_offload_deactivate()`, and `cxgb3_set_dummy_ops()`.
- Control paths: `cxgb_offload_ctl()` handles generic offload requests and delegates iSCSI to `cxgb_ulp_iscsi_ctl()` and RDMA to `cxgb_rdma_ctl()`.
- TID paths: `init_tid_tabs()`, `cxgb3_alloc_atid()`, `cxgb3_free_atid()`, `cxgb3_insert_tid()`, `cxgb3_remove_tid()`, `cxgb3_queue_tid_release()`, and `t3_process_tid_release_list()`.
- CPL dispatch paths: `cpl_handlers[]`, `t3_register_cpl_handler()`, `process_rx()`, and opcode-specific handlers such as `do_act_open_rpl()`, `do_cr()`, `do_abort_req_rss()`, `do_act_establish()`, `do_term()`, and `do_trace()`.
- Netevent integration: `nb_callback()`, `cxgb_neigh_update()`, `cxgb_redirect()`, and `set_l2t_ix()`.

## Control Flow

Module initialization calls `cxgb3_offload_init()`, which fills every CPL slot with `do_bad_cpl()` and registers built-in handlers for SMT/L2T/RTE replies, connection setup/teardown, RDMA, trace, DDP, and iSCSI opcodes. During PCI probe, `cxgb3_adapter_ofld()` initializes a `t3cdev` with dummy receive/neighbour handlers, send/control functions, adapter type, and list registration. When offload is opened, `cxgb3_offload_activate()` queries adapter limits through `dev->ctl`, allocates `struct t3c_data`, initializes L2T and TID maps, installs `process_rx()` and `t3_l2t_update()`, registers the netevent notifier on first adapter, and adds the adapter to the global offload adapter list.

Incoming offload packets reach `process_rx()`, which decodes the opcode from skb metadata populated by lower SGE code and dispatches to `cpl_handlers[opcode]`. Most handlers resolve the TID/STID/ATID to a `struct t3c_tid_entry`, then call the owning client's handler with its context. Unknown or clientless messages are logged and usually free the skb. Abort requests without a client get an abort reply built locally. Route redirects allocate a new L2T entry, notify each client's redirect callback, and optionally send `CPL_SET_TCB_FIELD` to update hardware TCB state.

Deactivation removes the adapter from the global list, unregisters the netevent notifier when it was the last adapter, frees TID maps, clears `l4opt`/`l2opt`, schedules RCU cleanup for L2T data, frees the no-fail skb, and releases `struct t3c_data`.

## Dependencies

The file depends on Linux list, mutex, rwlock, notifier, netevent, neighbour, VLAN, vmalloc/slab, skb, and RCU APIs. Local dependencies include `common.h`, `regs.h`, `cxgb3_ioctl.h`, `cxgb3_ctl_defs.h`, `cxgb3_defs.h`, `l2t.h`, `firmware_exports.h`, and `cxgb3_offload.h`. It relies on lower-level SGE/TP/MC7 helpers for RDMA control and on TID helper macros from the local offload device layer.

## Integration Points

- `cxgb3_main.c` calls adapter offload registration during probe, activation during netdev open/offload open, event notifications during port and doorbell state changes, and deactivation during close/remove.
- `l2t.c` supplies L2 table operations used for neighbour updates and route redirects.
- Firmware/CPL structures from `t3_cpl.h` and opcodes from `firmware_exports.h` define the wire format of generated replies and TID releases.
- Upper-layer iSCSI/RDMA/TOE clients register through `cxgb3_register_client()` and provide per-CPL handlers and optional redirect callbacks.
- Linux netevent notifier links kernel neighbour/redirect changes into offloaded hardware connection state.

## Risks

- `process_rx()` indexes `cpl_handlers[opcode]` without an explicit local bounds check; it relies on lower-layer opcode extraction being valid for `NUM_CPL_CMDS`.
- `T3C_DATA(tdev)` and `L2DATA(tdev)` must not be used before activation or after deactivation; many paths assume non-null offload state.
- TID release has a no-fail skb fallback and deferred work. Allocation failure, incomplete release lists, or teardown ordering can leak hardware TIDs or leave releases delayed.
- Client callback invocation happens under `cxgb3_db_lock` for add/remove/event paths; clients must not reenter registration paths in a way that deadlocks.
- Redirect handling scans all hardware TIDs, so it can be expensive and must correctly balance L2T references when updating TCB fields.
- Control requests read/write hardware registers and memory windows; they depend on `offload_running()` and `FULL_INIT_DONE` checks to avoid invalid hardware access.

## Test and Build Signals

Build signals include exported offload symbols resolving for protocol clients and no section mismatch around `__init cxgb3_offload_init()`. Runtime signals include client registration receiving add/remove callbacks, offload activation creating L2T/TID maps, successful active/passive connection CPL dispatch, TID release completions under memory pressure, neighbour updates programming L2T entries, redirects updating TCB L2T indices, and offload deactivation passing RCU/lockdep checks while traffic is shutting down.
