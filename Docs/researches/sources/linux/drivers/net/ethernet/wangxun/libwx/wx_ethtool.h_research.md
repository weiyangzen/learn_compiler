# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_ethtool.h

## Purpose

This header declares the common ethtool entry points implemented by `wx_ethtool.c` for Wangxun libwx Ethernet drivers. It is the public interface that PF and VF driver files include when wiring ethtool operations into a `net_device`.

## important APIs/data structures

- Statistics declarations cover `wx_get_sset_count`, `wx_get_strings`, `wx_get_ethtool_stats`, `wx_get_mac_stats`, `wx_get_pause_stats`, and `wx_get_ptp_stats`.
- Link and device identity declarations include `wx_get_drvinfo`, `wx_nway_reset`, `wx_get_link_ksettings`, and `wx_set_link_ksettings`.
- Configuration declarations include WOL, pause parameters, ring parameters, coalescing, channels, RSS indirection/key, RSS fields, and debug message level accessors.
- Timestamp capability is exposed through `wx_get_ts_info`.
- `wx_set_ethtool_ops_vf` gives VF drivers a single call to install the reduced VF ethtool table.

## control flow

- This file has no executable control flow. It defines the compile-time contract consumed by drivers and satisfied by `wx_ethtool.c`.
- Callers typically place these function pointers in a PF driver's `struct ethtool_ops`; VF callers can delegate table installation to `wx_set_ethtool_ops_vf`.

## Dependencies

- The prototypes depend on kernel networking types such as `struct net_device`, `struct ethtool_*`, `struct kernel_ethtool_*`, `struct ethtool_rxfh_param`, `struct ethtool_rxfh_fields`, and `struct netlink_ext_ack`.
- The header assumes those types are visible through the including translation unit's Linux networking headers or related libwx headers.

## integration points

- PF and VF Wangxun drivers include this header to reuse common ethtool behavior without duplicating statistics, RSS, coalescing, or timestamping code.
- It forms a boundary between user-visible ethtool callbacks and internal libwx state manipulated by `wx_hw.c`, `wx_lib.c`, and `wx_ptp.c`.

## Risks

- Prototype drift from `wx_ethtool.c` would break builds across all drivers that include this header.
- Because the header declares many callbacks but no operation table for PFs, each PF driver must wire only the callbacks supported by its hardware.
- Missing includes in a consumer can surface as type-resolution errors because this header does not include ethtool or netdevice headers itself.

## test/build signals

- Build signal: compiling PF/VF Wangxun drivers validates that each declaration matches its implementation and callback signature expected by the kernel.
- Runtime signal: successful `netdev->ethtool_ops` registration and ethtool command execution confirm correct integration.
- Failure signal: callback signature changes in the kernel ethtool API will produce compile errors at this header or at operation-table initializers.
