# Research: sources/linux/net/mac802154/iface.c

## Purpose

`iface.c` manages mac802154 network interfaces. It creates and removes WPAN and monitor netdevices, handles open/close and concurrency checks, sets MAC addresses and ioctl addresses, creates/parses IEEE 802.15.4 headers, initializes per-interface defaults and LLSEC state, and registers a netdevice rename notifier.

## Important APIs and Data Structures

- Public/internal entry points include `mac802154_wpan_update_llsec()`, `ieee802154_if_add()`, `ieee802154_if_remove()`, `ieee802154_remove_interfaces()`, `ieee802154_iface_init()`, and `ieee802154_iface_exit()`.
- Netdev operations are provided by `mac802154_wpan_ops` and `mac802154_monitor_ops`.
- Header operations include `ieee802154_header_ops` for WPAN-device header creation and `mac802154_header_ops` for Linux netdev hard-header creation/parsing.
- Important state includes `struct ieee802154_sub_if_data`, `struct ieee802154_local`, `struct wpan_dev`, LLSEC params, hardware address filters, and netdev address/type fields.

## Control Flow

Interface creation allocates a netdev, assigns a permanent or requested extended address, binds it to the PHY namespace/device, initializes type-specific state, registers the netdevice, and appends it to the RCU-protected local interface list. Open checks whether concurrent running interfaces are compatible, configures hardware state for the first open interface, starts the driver, marks the subinterface running, and starts the netdev queue. Close aborts active scan/beacon work for the interface, stops the queue, decrements open count, clears running state, and stops hardware when the last interface closes.

Header creation chooses short or extended source addresses, applies LLSEC header settings, pushes an IEEE 802.15.4 header, records MAC header length, and enforces maximum payload size. Address-setting paths require interfaces to be down, update WPAN/lowpan addresses, and refresh LLSEC parameters. Removal unlinks from the interface list, synchronizes RCU, and unregisters the netdevice.

## Dependencies

The file depends on netdevice/module/ARP/IEEE 802.15.4 headers, nl802154, mac802154, IEEE 802.15.4 netdev APIs, cfg802154, internal `ieee802154_i.h`, and driver wrappers from `driver-ops.h`.

## Integration Points

`cfg.c` calls interface add/remove operations. TX callbacks dispatch to `ieee802154_subif_start_xmit()` or `ieee802154_monitor_start_xmit()`. LLSEC setup integrates with `mac802154_llsec_*` helpers and MLME ops. Driver wrappers start/stop/configure hardware during interface open. The netdevice notifier keeps cached interface names synchronized after renames.

## Risks

Concurrent interface support is intentionally constrained; non-monitor interfaces must share compatible MAC settings because one PHY is shared. Header construction mutates SKBs and depends on enough headroom and correct payload-size checks. LLSEC defaults and per-packet overrides can reject frames if security state conflicts. Interface removal must respect RCU and RTNL locking. The listed source shows duplicated `ASSERT_RTNL()` and `memset(dev->broadcast, ...)` lines; those are low-level snapshot anomalies to watch during builds/reviews.

## Test and Build Signals

Build signals include successful compilation with node, coordinator, monitor, LLSEC, lowpan pointer, and notifier support. Runtime signals include successful interface add/remove, correct netdev type and MTU/headroom/tailroom, expected open/close start-stop counts, `-EBUSY` for incompatible concurrent interfaces or address changes while up, correct header creation for short and extended addressing, LLSEC parameter updates after address changes, and rename notifier updating `sdata->name`.
