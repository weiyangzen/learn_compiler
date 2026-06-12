# Research: sources/linux/tools/testing/selftests/drivers/net/hw/gro_hw.py

## Purpose
validates hardware GRO behavior and queue stats by steering traffic, toggling hardware GRO features, and comparing coalescing counters.

## Important APIs/Data Structures
- Functions/classes: `_get_queue_stats`, `_resolve_dmac`, `_setup_isolated_queue`, `_run_gro_test`, `_require_hw_gro_stats`, `_set_ethtool_feat`, `_setup_hw_gro`, `_check_gro_stats`, `test_gro_stats_single`, `test_gro_stats_full`, `test_gro_order`, `main`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as _get_queue_stats, _resolve_dmac, _setup_isolated_queue, _run_gro_test, _require_hw_gro_stats, _set_ethtool_feat, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import glob`
- `import re`
- `from lib.py import ksft_run, ksft_exit, ksft_pr`
- `from lib.py import ksft_eq, ksft_ge, ksft_variants`
- `from lib.py import NetDrvEpEnv, NetdevFamily`
- `from lib.py import KsftSkipEx`
- `from lib.py import bkg, cmd, defer, ethtool, ip`
- `ip`
- `ethtool`
- `ping`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
