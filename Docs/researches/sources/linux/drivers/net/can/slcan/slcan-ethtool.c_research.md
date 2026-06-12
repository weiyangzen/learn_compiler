# Research: sources/linux/drivers/net/can/slcan/slcan-ethtool.c

## Purpose
This file provides slcan-specific ethtool operations, mainly a private flag that asks the adapter to reset errors on netdev open.

## Important APIs/data structures
`slcan_priv_flags_strings` defines the visible private flag name `err-rst-on-open`. The exported `slcan_ethtool_ops` implements `.get_strings`, `.get_priv_flags`, `.set_priv_flags`, `.get_sset_count`, and timestamp info. It calls `slcan_err_rst_on_open()` and `slcan_enable_err_rst_on_open()` from the core file.

## Control flow
Etthool string queries copy the private flag name for `ETH_SS_PRIV_FLAGS`. Flag reads convert core command state into `SLCAN_PRIV_FLAGS_ERR_RST_ON_OPEN`. Flag writes translate the bit back into a boolean and defer validation to the core helper, which rejects changes while the interface is running. Set-count returns the number of private flags or `-EOPNOTSUPP`.

## Dependencies
It depends on Linux ethtool, netdevice, SocketCAN device declarations, and `slcan.h`. The implementation also uses the generic `ethtool_op_get_ts_info`.

## Integration points
`slcan-core.c` installs `&slcan_ethtool_ops` on each allocated netdevice. When enabled, the core open path sends the SLCAN `F\r` command after bitrate setup and before opening/listen-only mode.

## Risks
Only one private flag is currently masked; adding flags requires rejecting unknown bits or explicitly preserving semantics. Because changes are blocked while the interface is running by the core helper, userspace must bring the CAN netdev down before toggling this behavior.

## Test/build signals
Build must link with `slcan-core.o` because helper functions are external to this file. Runtime signals are visible through `ethtool --show-priv-flags` and `--set-priv-flags`, plus open-path serial traces showing `F\r` when the flag is enabled.
