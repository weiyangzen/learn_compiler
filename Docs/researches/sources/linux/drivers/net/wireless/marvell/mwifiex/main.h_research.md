# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/main.h

## Purpose

`main.h` is the primary shared header for mwifiex core driver code. It pulls together kernel, firmware, bus, and local driver headers; defines central constants and debug helpers; declares the main adapter/private data structures; defines bus callback interfaces; and publishes prototypes used across command, scan, join, WMM, cfg80211, TDLS, DFS, power, debug, and bus modules.

## Important APIs/Data Structures

- Debug and global constants:
  - `enum MWIFIEX_DEBUG_LEVEL`, `MWIFIEX_DEFAULT_DEBUG_MASK`, `mwifiex_dbg()`, and `mwifiex_dbg_dump()`
  - driver mode bits, queue thresholds, scan timings, dump size, packet type IDs, USB type markers, and timeout thresholds
- Runtime state enums:
  - `enum MWIFIEX_HARDWARE_STATUS`
  - `enum MWIFIEX_802_11_POWER_MODE`
  - `enum MWIFIEX_PS_STATE`
  - `enum mwifiex_iface_type`
  - BA, work flag, and adapter work flag enums
- Data path and WMM:
  - `struct mwifiex_ra_list_tbl`
  - `struct mwifiex_tid_tbl`
  - `struct mwifiex_wmm_desc`
  - `struct mwifiex_tx_param`
  - `struct mwifiex_tx_aggr`
  - BA/reorder stream structures
- Connection and scan state:
  - `struct mwifiex_bssdescriptor`
  - `struct mwifiex_current_bss_params`
  - `struct mwifiex_802_11_security`
  - `struct mwifiex_private`
- Adapter and bus integration:
  - `struct mwifiex_if_ops`
  - `struct mwifiex_adapter`
  - `struct cmd_ctrl_node`
  - `struct mwifiex_bss_prio_tbl`
- AP/TDLS station state:
  - `struct mwifiex_sta_node`
  - `struct mwifiex_tdls_capab`
  - `struct mwifiex_auto_tdls_peer`
- Inline helpers:
  - `mwifiex_queuing_ra_based()`
  - `mwifiex_copy_rates()`
  - `mwifiex_get_priv_by_id()`
  - `mwifiex_get_priv()`
  - `mwifiex_get_unused_bss_num()`
  - `mwifiex_get_unused_priv_by_bss_type()`
  - `mwifiex_netdev_get_priv()`
  - `mwifiex_is_skb_mgmt_frame()`
  - `mwifiex_11h_get_csa_closed_channel()`
  - `mwifiex_is_any_intf_active()`
  - `mwifiex_is_tdls_link_setup()`
  - wake IRQ enable/disable helpers

## Control Flow

As a header, `main.h` mostly defines contracts. Its inline helper flow includes:

1. BSS/private lookup helpers scan `adapter->priv[]` by BSS number/type, role, or unused slot.
2. Queueing helpers decide whether RA-based queuing applies for station/P2P client versus AP/ad-hoc cases.
3. Rate copy helper appends zero-terminated rate entries up to `MWIFIEX_SUPPORTED_RATES`.
4. Management-frame detection reads the first little-endian word of an skb and compares against `PKT_TYPE_MGMT`.
5. CSA closed-channel helper clears expired channel switch state based on `jiffies`.
6. Wake helpers enable or disable the optional platform wake IRQ and IRQ wake state.

The larger runtime flow is represented by prototypes: adapter add/remove, firmware init/shutdown, command processing, scan/association, TX/RX, power save, AP config, TDLS, DFS, debug, and coredump operations.

## Dependencies

- Includes many Linux kernel headers for modules, completions, skbs, netdev/ethernet, firmware, device tree, interrupts, IO, platform devices, PM runtime, allocation, and workqueues.
- Includes mwifiex local headers: `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `pcie.h`, `usb.h`, and `sdio.h`.
- Uses cfg80211/mac80211-style types such as `struct wiphy`, `struct wireless_dev`, `struct cfg80211_bss`, `struct cfg80211_scan_request`, `struct cfg80211_chan_def`, `struct ieee80211_channel`, and `enum nl80211_iftype`.
- Depends on firmware ABI structs from `fw.h` and request/debug structs from `ioctl.h`.

## Integration Points

- Every implementation file in this subset includes `main.h` directly or indirectly.
- `main.c` defines many prototypes declared here and uses `mwifiex_adapter`, `mwifiex_private`, `mwifiex_if_ops`, netdev helpers, and debug helpers.
- `init.c` initializes fields declared here: locks, queues, WMM state, power-save state, BSS priority tables, work flags, timers, and adapter/private defaults.
- `join.c` uses `mwifiex_bssdescriptor`, current BSS state, security fields, WMM state, prototypes, and inline helpers.
- `ie.c` uses private custom IE fields and the public management IE prototypes declared here.
- Bus-specific code implements `struct mwifiex_if_ops` and calls `mwifiex_add_card()`/`mwifiex_remove_card()`.
- Command, event, cfg80211, WMM, TDLS, DFS, and debug modules share prototypes and state objects from this header.

## Risks

- `struct mwifiex_private` and `struct mwifiex_adapter` are large shared mutable state objects. Field invariants are distributed across many files, so unrelated changes can create subtle lifecycle or concurrency bugs.
- The bus callback table is optional in places. Callers must continue checking function pointers before invoking optional operations.
- Inline lookup helpers return the first matching slot and do not take locks; callers must use them in contexts where interface lifetime is stable.
- Netdev private extraction assumes a stored pointer encoded as `unsigned long` in `netdev_priv()`. Interface allocation must preserve that layout.
- Queue thresholds and timing constants tune flow control and power management; changing them can affect throughput, latency, and firmware sleep behavior.
- Wake IRQ helpers depend on `wake_by_wifi` compensating for an IRQ disabled inside the handler; misuse can imbalance IRQ enable/disable calls.

## Test/Build Signals

- Build all mwifiex implementation files together; this header is the central dependency and will expose missing types, prototypes, or include-order errors.
- Static analysis should focus on lockless access to `adapter->priv[]`, optional `if_ops` callbacks, and lifetime of netdev/wiphy/workqueue fields.
- Runtime signals include successful add/remove/reinit, scan/association, AP start, TDLS, DFS CAC/channel switch, power save, and device dump paths.
- Debug-mask tests should confirm `_mwifiex_dbg()` honors masks and works before/after `adapter->dev` is available.
- Multi-interface tests should exercise STA/AP/P2P private allocation and lookup helpers.
