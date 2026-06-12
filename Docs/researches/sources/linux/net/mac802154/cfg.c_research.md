# Research: sources/linux/net/mac802154/cfg.c

## Purpose

`cfg.c` implements mac802154's `cfg802154_ops` bridge. It maps cfg802154 requests for interface management, channel/PHY/MAC parameter changes, power management, scanning, beaconing, association/disassociation, and optional LLSEC table operations onto mac802154 internals and driver operation wrappers.

## Important APIs and Data Structures

- Exports `mac802154_config_ops`, the central `struct cfg802154_ops` instance.
- Interface callbacks include deprecated and current add/delete virtual interface hooks.
- PHY/MAC callbacks cover channel, CCA mode, CCA ED level, TX power, PAN ID, short address, CSMA backoff, frame retries, LBT, and default ACK request.
- PAN-management callbacks cover scan trigger/abort, beacon start/stop, association, and disassociation.
- Optional experimental LLSEC callbacks expose table locking, parameter, key, device, device-key, and security-level operations.

## Control Flow

Most setters assert RTNL, skip work when the value is unchanged, call a driver wrapper when hardware state must change, and update cached cfg802154/mac802154 state on success. Suspend holds the queue, waits for network quiescence, stops hardware, and marks the local device suspended; resume restarts hardware when interfaces are open, releases the queue, and clears suspension.

Association allocates a parent PAN device, preloads PAN filtering to receive the response, performs association, programs the assigned short address, then commits `wpan_dev` state. Disassociation either leaves a parent, notifying/removing children first, or removes a child device. Experimental LLSEC callbacks lock `sdata->sec_mtx`, call LLSEC helpers, and unlock.

## Dependencies

The file depends on RTNL/cfg802154 APIs, internal `ieee802154_i.h`, driver wrappers from `driver-ops.h`, and its public declaration in `cfg.h`. It calls scan, beacon, association, disassociation, LLSEC, and interface helpers declared in the internal header.

## Integration Points

`main.c` or PHY registration code installs `mac802154_config_ops` into the wpan PHY. Userspace netlink operations arrive through cfg802154 and are dispatched here. Driver-facing changes are routed through `drv_*` wrappers, while interface lifecycle is delegated to `iface.c`.

## Risks

RTNL assumptions are central; calling setters without RTNL can race interface and PHY state. Association temporarily changes hardware filters and must roll back on failure. Disassociation mutates parent/child lists and hardware filters, so partial driver failures can leave software and hardware state divergent. The listed source shows duplicated tokens in `ieee802154_set_max_frame_retries()` and a duplicated `mutex_unlock()` in the LLSEC table unlock path, which are significant build/runtime risk signals for this snapshot.

## Test and Build Signals

Build signals include compilation with and without `CONFIG_PM` and `CONFIG_IEEE802154_NL802154_EXPERIMENTAL`. Runtime signals include successful netlink interface add/delete, channel and PHY parameter changes reflected in driver callbacks and cached state, scan/beacon busy checks, association/disassociation state transitions, suspend/resume queue behavior, and LLSEC operations without mutex imbalance.
