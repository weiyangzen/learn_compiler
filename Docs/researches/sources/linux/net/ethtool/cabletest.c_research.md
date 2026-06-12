# Research: sources/linux/net/ethtool/cabletest.c

## Purpose
This file implements ethtool netlink cable test and time-domain reflectometry actions. It starts PHY cable tests, broadcasts start/completion notifications, and provides exported helpers for PHY drivers to append cable result, fault length, amplitude, pulse, and step data to notifications.

## Important APIs and Data Structures
Important policies are `ethnl_cable_test_act_policy`, `ethnl_cable_test_tdr_act_policy`, and the TDR config policy. Action entry points are `ethnl_act_cable_test()` and `ethnl_act_cable_test_tdr()`. Exported helper APIs include `ethnl_cable_test_alloc()`, `ethnl_cable_test_free()`, `ethnl_cable_test_finished()`, `ethnl_cable_test_result_with_src()`, `ethnl_cable_test_fault_length_with_src()`, `ethnl_cable_test_amplitude()`, `ethnl_cable_test_pulse()`, and `ethnl_cable_test_step()`. Runtime state is stored in `phydev->skb`, `phydev->ehdr`, and `phydev->nest`.

## Control Flow
For a normal cable test, the action parses a PHY-aware ethtool header, locks RTNL and netdev ops, resolves the target `phy_device`, checks `ethtool_phy_ops->start_cable_test`, begins ethtool ops, calls the PHY op, and multicasts a started notification on success. TDR action first parses optional config, defaulting to 1 m step from 1 m through 150 m for all pairs, validates ranges and pair IDs, then calls `start_cable_test_tdr`. PHY drivers later allocate a completion skb, append nested result samples, and call `ethnl_cable_test_finished()` to multicast the completed notification.

## Dependencies
The file depends on PHY core types, ethtool generic netlink helpers, `ethtool_phy_ops`, RTNL locking, netdev operation locks, and multicast notification helpers in `netlink.h`. It also depends on cable-test attribute definitions from `linux/ethtool_netlink.h`.

## Integration Points
The file is the netlink front end for PHY driver cable diagnostics. PHY drivers call the exported GPL helpers while generating asynchronous result notifications. User space observes `ETHTOOL_MSG_CABLE_TEST_NTF` and `ETHTOOL_MSG_CABLE_TEST_TDR_NTF`.

## Risks
Notification construction is stateful through fields embedded in `phy_device`; concurrent tests or failure paths must free skb state correctly. TDR config rejects zero or too-large step sizes and distances beyond `MAX_CABLE_LENGTH_CM`; relaxing those limits can inflate notification size. Lock ordering around RTNL, netdev ops, and PHY callbacks must stay consistent.

## Test and Build Signals
Build coverage requires `CONFIG_ETHTOOL_NETLINK`. Runtime signals include successful start notifications, completed multicast messages with nested results, extack errors for invalid TDR config, and driver cable-test callbacks returning expected errno values.
