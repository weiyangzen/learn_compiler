# Research: sources/linux/tools/testing/selftests/drivers/net/queues.py

## Purpose
This Python kselftest validates netdev generic netlink queue and NAPI reporting. It compares reported RX/TX queues against sysfs, checks queue count updates after ethtool channel changes, verifies down-device errors, and probes AF_XDP queue annotation.

## Important APIs/data structures
Helpers include `sys_get_queues`, `nl_get_queues`, `check_xsk`, `get_queues`, `addremove_queues`, and disruptive `check_down`. It uses `NetdevFamily`, `EthtoolFamily`, `NetDrvEnv`, `NlError`, `xdp_helper`, and `/sys/class/net/.../queues`.

## Control flow
`main` creates `NetDrvEnv` with `queue_count=100` and runs four cases. The queue count tests dump netlink queues and compare to sysfs. The add/remove test changes ethtool RX or combined channels down by one then restores. The down test checks `queue_get` and `napi_get` return `ENOENT` while the interface is down. The XSK test starts `xdp_helper` and validates only configured queue ID 0 carries `xsk` metadata.

## Dependencies
It depends on netdev netlink family support, ethtool channels, AF_XDP helper binary, sysfs queue directories, root permissions, and the Python kselftest library.

## Integration points
The file ties sysfs queue representation, ethtool channel configuration, AF_XDP socket state, and netdev generic netlink queue/NAPI APIs.

## Risks
Unsupported queue-get or AF_XDP support leads to skips. `check_down` is disruptive and temporarily brings the interface down, so it relies on `defer` to restore link state.

## Test/build signals
`ksft_run` reports individual cases. Expected netlink errors are asserted with `ksft_raises`; unsupported features raise `KsftSkipEx`.
