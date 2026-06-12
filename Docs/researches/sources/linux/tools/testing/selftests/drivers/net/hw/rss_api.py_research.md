# Research: sources/linux/tools/testing/selftests/drivers/net/hw/rss_api.py

## Purpose
This file contains API-level RSS tests focused on parity between ethtool netlink and legacy ethtool ioctl behavior. It covers RSS indirection table setting, hash key changes, flow-hash field configuration, input transform interactions, context creation/deletion, and netlink notifications.

## Important APIs and Data Structures
The primary API is `EthtoolFamily.rss_get()`, `rss_set()`, `rss_create_act()`, and `rss_delete_act()`. Helpers translate ioctl textual flow-hash output into either netlink field names or legacy `sdfn`-style strings. `NlError`, `CmdExitFailure`, and `ksft_raises()` capture expected rejection paths.

## Control Flow
`main()` attaches `EthtoolFamily` to `NetDrvEnv` and runs all `test_` functions from globals. Tests first require at least two RX queues where needed. They then perform specific mutations, install deferred restoration, compare netlink reads with ioctl reads, poll subscribed netlink notifications, and assert error paths for invalid devices, invalid queues, busy context IDs, and unsupported multi-step `input-xfrm` transitions.

## Dependencies
The script depends on ethtool netlink RSS support, legacy ethtool operations, at least two RX queues for indirection/context cases, and notification support from the ethtool family. It intentionally uses a real NIC by passing `nsim_test=False`.

## Integration Points
It validates the driver-facing ethtool RSS implementation and the kernel ethtool netlink ABI. It also tests interoperability with command-line ethtool operations forced through ioctl by `--disable-netlink`.

## Risks
Some cases depend on current kernel limitations, such as expecting combined flow-hash and input-transform changes to fail in particular orderings. Notification polling uses short timeouts, so scheduling delays can cause false failures. The flow-hash parser must be updated if ethtool textual descriptions change.

## Test and Build Signals
Success means configurations round-trip consistently, notifications are emitted once per change, invalid inputs fail with expected errors, and context creation/deletion reports correct IDs. Skips are mostly implicit through queue requirements or unsupported RSS features.
