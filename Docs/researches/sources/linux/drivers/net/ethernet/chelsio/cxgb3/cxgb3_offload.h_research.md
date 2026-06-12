# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_offload.h

## Purpose

This header defines the public offload-facing contract for the Chelsio T3 `cxgb3` driver. It exposes adapter offload registration, activation/deactivation, CPL dispatch registration, client callbacks, and TID allocation services used by TOE/iSCSI/RDMA upper-layer code.

## Important APIs and Data Structures

- `cxgb3_offload_init()`, `cxgb3_adapter_ofld()`, `cxgb3_adapter_unofld()`, `cxgb3_offload_activate()`, and `cxgb3_offload_deactivate()` define lifecycle entry points implemented in `cxgb3_offload.c` and called from the main PCI/netdev driver.
- `cxgb3_register_client()` and `cxgb3_unregister_client()` let offload clients receive add/remove/event callbacks for each activated `struct t3cdev`.
- `struct cxgb3_client` describes an offload client: name, adapter add/remove callbacks, per-CPL client handlers, route redirect callback, list linkage, and event callback.
- `cxgb3_alloc_atid()`, `cxgb3_free_atid()`, `cxgb3_insert_tid()`, `cxgb3_remove_tid()`, and `cxgb3_queue_tid_release()` expose active-open and hardware TID bookkeeping.
- `struct t3c_tid_entry`, `union listen_entry`, and `union active_open_entry` are the table entries used to map firmware TIDs/STIDs/ATIDs to client contexts.
- `struct tid_info` stores TID, server-TID, and active-open tables plus free lists, base indices, counters, and separate locks for ATID and STID pools.
- `struct t3c_data` is the per-offload-device extension stored in `t3cdev->l4opt`; it holds MTU information, TID maps, deferred TID release state, and a no-fail skb.
- CPL handler types are split between client-context handlers (`cxgb3_cpl_handler_func`) and global opcode handlers (`cpl_handler_func`).

## Control Flow

The header itself has no executable control flow beyond `cplhdr()`, which returns `skb->data`, and `T3C_DATA(dev)`, which casts `t3cdev->l4opt` into `struct t3c_data *`. Its declarations imply the runtime path: the main driver prepares a `t3cdev`, activates offload data, registers global CPL handlers, clients register callbacks, and CPL messages are dispatched through TID entries to client contexts.

## Dependencies

This header depends on Linux list and skb primitives plus local Chelsio headers `l2t.h`, `t3cdev.h`, and `t3_cpl.h`. It also depends indirectly on Linux network types such as `struct net_device`, `struct dst_entry`, and `struct sk_buff`, and on local TID helper macros expected from the T3 control-device layer.

## Integration Points

- `cxgb3_main.c` calls the adapter offload lifecycle functions while probing, opening, closing, and removing a device.
- `cxgb3_offload.c` implements all declarations and uses `T3C_DATA()` as its primary per-device state accessor.
- `l2t.c` uses `cxgb3_ofld_send()` for hardware writes and exposes L2 table entries to client redirect callbacks.
- Upper-layer protocol drivers register `struct cxgb3_client` instances and receive CPLs through the handler table in each client.

## Risks

- `T3C_DATA(dev)` relies on type punning through `t3cdev->l4opt`; misuse before activation or after deactivation can produce null or stale state.
- The TID APIs require clients to balance inserts/removals and handle deferred release correctly; a leaked or reused TID can misroute connection events.
- Handler arrays in `struct cxgb3_client` must be sized and indexed consistently with `NUM_CPL_CMDS`; invalid opcode assumptions can cause bad dispatch.
- Locking is split across offload code and per-table locks, so callers must respect API context expectations such as softirq-safe paths.

## Test and Build Signals

This header is covered by compiling `drivers/net/ethernet/chelsio/cxgb3/` with offload users enabled. Useful signals include successful resolution of all declared symbols from `cxgb3_offload.c`, no sparse/lockdep warnings around `T3C_DATA()` users, and runtime offload-client registration plus connection setup/teardown tests that exercise ATID/TID allocation and CPL dispatch.
