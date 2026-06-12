# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sp.h

## Purpose

`bnx2x_sp.h` declares the slow-path verb interface used by the bnx2x driver. It defines the object model, command flags, state enums, parameter blocks, callback signatures, and public initializer/configuration APIs implemented in `bnx2x_sp.c`.

The header is the contract between higher driver code and the slow-path implementation. Callers build typed parameter structures, set ramrod/control flags, and invoke configuration or state-change functions; the implementation then chooses chip-specific firmware encodings and completion handling.

## Important APIs/Data Structures

- General ramrod flags include `RAMROD_TX`, `RAMROD_RX`, `RAMROD_COMP_WAIT`, `RAMROD_DRV_CLR_ONLY`, `RAMROD_RESTORE`, `RAMROD_EXEC`, `RAMROD_CONT`, and `RAMROD_RETRY`.
- `struct bnx2x_raw_obj` captures common slow-path state: function/client/CID identity, DMA ramrod buffer, pending-state bit, object type, and pending/wait callbacks.
- `struct bnx2x_exe_queue_obj` defines a reusable execution queue with `exe_queue`, `pending_comp`, a spinlock, chunk length, an owner pointer, and virtual callbacks for validate/remove/optimize/execute/get.
- `struct bnx2x_vlan_mac_obj` combines a raw object, configured-rule registry, execution queue, MAC/VLAN credit pools, ramrod command ID, and callbacks for add/delete/move checks, credit accounting, rule encoding, delete-all, restore, completion, and waiting.
- `struct bnx2x_rx_mode_obj`, `struct bnx2x_mcast_obj`, and `struct bnx2x_rss_config_obj` model receive-mode, multicast, and RSS configuration.
- `struct bnx2x_queue_sp_obj` and `struct bnx2x_func_sp_obj` are state-machine objects for per-queue and per-function lifecycle commands.
- `struct bnx2x_credit_pool_obj` defines the credit pool contract for available MAC/VLAN resources and optional CAM offsets.

## Control Flow

Callers initialize objects first with APIs such as `bnx2x_init_mac_obj()`, `bnx2x_init_vlan_obj()`, `bnx2x_init_vlan_mac_obj()`, `bnx2x_init_rx_mode_obj()`, `bnx2x_init_mcast_obj()`, `bnx2x_init_rss_config_obj()`, `bnx2x_init_queue_obj()`, and `bnx2x_init_func_obj()`. Initialization supplies firmware buffer addresses, IDs, state-bit storage, object type, and any backing credit pools or driver operations.

Configuration requests are then expressed through command parameter structures. VLAN/MAC callers fill `struct bnx2x_vlan_mac_ramrod_params` and call `bnx2x_config_vlan_mac()` or `bnx2x_vlan_mac_move()`. Multicast callers fill `struct bnx2x_mcast_ramrod_params` and choose a `enum bnx2x_mcast_cmd`. RSS callers fill `struct bnx2x_config_rss_params`. Queue and function callers fill `struct bnx2x_queue_state_params` or `struct bnx2x_func_state_params` with the requested command and command-specific union member.

Completions flow back through object callbacks declared in the structures. Queue and function objects expose `complete_cmd()` and `wait_comp()`. VLAN/MAC and multicast objects expose `complete()` or `wait_comp()` callbacks and state bits that completion code uses to wake or continue pending work.

## Dependencies

- The header forward-declares `struct bnx2x` and `struct eth_context`, but it depends on kernel and driver types visible to includers, including `u8`, `u16`, `u32`, `u64`, `dma_addr_t`, `atomic_t`, `spinlock_t`, `mutex`, `list_head`, and Ethernet constants such as `ETH_ALEN`.
- It references firmware/HW constants and structures supplied by other bnx2x headers, including `MAX_MAC_CREDIT_E2`, `MAX_VLAN_CREDIT_E2`, `T_ETH_INDIRECTION_TABLE_SIZE`, `MAX_TRAFFIC_TYPES`, `MAX_VLAN_PRIORITIES`, `priority_cos`, and NIG register sizing constants.
- Public APIs are implemented by `bnx2x_sp.c`; callers must also coordinate with completion and event-ring code that interprets firmware echoes and clears pending state.

## Integration Points

- Higher-level device open, close, queue setup, feature-change, multicast-list, VLAN, MAC, RSS, AFEX, PTP/timesync, and firmware load/unload paths use these declarations to drive slow-path operations.
- Credit macros `PF_MAC_CREDIT_E2()`, `BNX2X_VFS_VLAN_CREDIT()`, and `PF_VLAN_CREDIT_E2()` integrate slow-path resource accounting with SR-IOV VF reservations and per-function resource division.
- `struct bnx2x_func_sp_drv_ops` is an integration seam for hardware and firmware setup: the slow-path function object calls driver-provided init/reset/firmware/gunzip routines while preserving a common state-machine contract.
- `union bnx2x_qable_obj` currently exposes VLAN/MAC queueable ownership, allowing the generic execution queue to call owner-specific callbacks without knowing the concrete object type.

## Risks

- Many fields are callback-driven and must be initialized before use. A partially initialized object can dereference null function pointers or use the wrong chip-specific ramrod format.
- The header exposes many bit positions rather than typed flag wrappers. Callers must set bits in the correct flag word: ramrod flags, VLAN/MAC flags, RX accept flags, multicast commands, queue update flags, queue setup flags, function update flags, and RSS flags are not interchangeable.
- Queue and function state enums are strict contracts. Sending a command from the wrong state yields `-EINVAL` or `-EBUSY`, and asynchronous callers must respect pending completion semantics.
- Several comments document special behavior, such as `RAMROD_RETRY` being valid only from sleepable non-completion context and multicast `SET` being unsupported on E1/E1H. Callers that ignore these constraints can deadlock or fail at runtime.
- Resource accounting depends on pairing credit pool initialization with the correct object type. MAC, VLAN, and VLAN-MAC objects consume different pools and, on older chips, different CAM offset handling.

## Test/Build Signals

- Build signal: this header must compile cleanly anywhere slow-path objects are initialized or configured, with all firmware constants and kernel types already visible through the including driver headers.
- API signal: each declared public initializer should be paired with later calls to the corresponding configuration or state-change function using a fully populated parameter structure.
- State-machine signal: `bnx2x_queue_state_change()` and `bnx2x_func_state_change()` should return pending status only when asynchronous ramrods are expected, and `0` after waited operations complete.
- Filter signal: VLAN/MAC and multicast APIs should preserve registry consistency across add, delete, restore, move, and delete-all flows while respecting credit limits.
- RSS signal: `bnx2x_config_rss()` should update the stored indirection table retrievable by `bnx2x_get_rss_ind_table()`.
- Cleanup signal: callers using `RAMROD_DRV_CLR_ONLY` should observe driver-side state cleanup without depending on firmware completion.
