# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_ptp.h

## Purpose

This header declares the common Wangxun libwx PTP and hardware timestamping API implemented by `wx_ptp.c`. It exposes PHC lifecycle, reset, suspend/stop, RX timestamp conversion, PPS event handling, and netdev hwtstamp get/set helpers to the rest of the driver.

## important APIs/data structures

- Lifecycle declarations: `wx_ptp_init`, `wx_ptp_reset`, `wx_ptp_reset_cyclecounter`, `wx_ptp_suspend`, and `wx_ptp_stop`.
- Event/timestamp declarations: `wx_ptp_check_pps_event` and `wx_ptp_rx_hwtstamp`.
- Netdev timestamp configuration declarations: `wx_hwtstamp_get` and `wx_hwtstamp_set`.
- The prototypes depend on `struct wx`, `struct sk_buff`, `struct net_device`, `struct kernel_hwtstamp_config`, and `struct netlink_ext_ack`.

## control flow

- The header has no executable control flow. It defines the PTP entry points used by data-path, ethtool/netdev, interrupt, reset, suspend, and close paths.
- Normal lifecycle calls initialize PTP after device setup, reset the cyclecounter when hardware timing parameters change, suspend activity before power/reset transitions, and stop/unregister the PHC during teardown.

## Dependencies

- Requires including files to provide Linux netdevice, skb, hwtstamp, and extack type definitions.
- The API is backed by PTP/timecounter state in `struct wx` and register access definitions from `wx_type.h`.

## integration points

- `wx_lib.c` uses `wx_ptp_rx_hwtstamp` on RX and schedules TX timestamp work around `wx->ptp_clock`.
- `wx_ethtool.c` reports timestamp capabilities and PTP stats that depend on this module.
- PF driver hwtstamp netdev operations can directly call `wx_hwtstamp_get` and `wx_hwtstamp_set`.
- Hardware interrupt paths can call `wx_ptp_check_pps_event` for PPS target events.

## Risks

- Callers must not use these functions before `struct wx` PTP state and hardware registers are initialized.
- `wx_ptp_suspend` and `wx_ptp_stop` have distinct semantics: suspend stops activity but preserves the clock, while stop unregisters it.
- Timestamp configuration requires the netdev to be running, so callers must handle `-EINVAL` during down states.

## test/build signals

- Build signal: this header should stay synchronized with exported symbols in `wx_ptp.c` and with current kernel hwtstamp prototypes.
- Runtime signal: successful PHC registration, hwtstamp ioctl handling, RX/TX timestamp delivery, and clean PHC unregister validate consumers.
- Failure signal: unresolved symbols or stale callback signatures indicate drift between this header and implementation or netdev users.
