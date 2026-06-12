# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/filter.h

## Purpose

This header defines the firmware multicast filtering command used to configure which multicast frames firmware should pass or drop for a MAC port.

## Important APIs/data structures

- `MAX_PORT_ID_NUM` defines the firmware port selector range.
- `MAX_MCAST_FILTERING_ADDRESSES` bounds the multicast address list.
- `struct iwl_mcast_filter_cmd` carries self-filtering, port ID, address count, pass-all mode, BSSID, padding, and a flexible multicast address list.

## Control flow

Callers build `iwl_mcast_filter_cmd` when multicast filter state changes, usually from mac80211 multicast list or power-save policy. If `pass_all` is set, firmware should pass multicast regardless of the address list; otherwise `count` and `addr_list` define the accepted addresses for `port_id`.

## Dependencies

It includes `fw/api/mac.h` and relies on kernel packed and integer definitions from includers. The command ID is `MCAST_FILTER_CMD` in `commands.h`.

## Integration points

Power-save, WoWLAN, station association, and multicast list update flows use this structure to offload multicast filtering to firmware. The BSSID ties filtering to the current association.

## Risks

The flexible `addr_list` must be padded and sized for DWORD alignment as documented. `count` must not exceed `MAX_MCAST_FILTERING_ADDRESSES`, and `port_id` must stay within firmware-supported range. Incorrect pass-all or self-filtering flags can cause missed multicast traffic or unnecessary wakeups.

## Test/build signals

Build signals are successful compilation of multicast filter command senders. Runtime signals include accepted `MCAST_FILTER_CMD`, correct multicast reception after address-list changes, and reduced multicast wakeups when filtering is enabled.
