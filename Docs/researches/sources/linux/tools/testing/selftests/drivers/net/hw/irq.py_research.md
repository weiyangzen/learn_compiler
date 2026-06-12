# Research: sources/linux/tools/testing/selftests/drivers/net/hw/irq.py

## Purpose
tests NIC IRQ reporting and affinity behavior across queue reconfiguration, XDP queue changes, and interface down/up transitions.

## Important APIs/Data Structures
- Functions/classes: `read_affinity`, `write_affinity`, `check_irqs_reported`, `_check_reconfig`, `check_reconfig_queues`, `check_reconfig_xdp`, `check_down`, `main`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as read_affinity, write_affinity, check_irqs_reported, _check_reconfig, check_reconfig_queues, check_reconfig_xdp, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `from lib.py import ksft_run, ksft_exit`
- `from lib.py import ksft_ge, ksft_eq`
- `from lib.py import KsftSkipEx`
- `from lib.py import ksft_disruptive`
- `from lib.py import EthtoolFamily, NetdevFamily`
- `from lib.py import NetDrvEnv`
- `from lib.py import cmd, ip, defer`
- `ethtool`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
