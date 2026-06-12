# Research: sources/linux/tools/testing/selftests/drivers/net/hw/devlink_rate_tc_bw.py

## Purpose
tests devlink rate traffic-class bandwidth distribution by configuring VFs, VLANs, bridge forwarding, devlink rate objects, and parallel bandwidth measurements.

## Important APIs/Data Structures
- Functions/classes: `setup_vf`, `setup_vlans_on_vf`, `get_vf_info`, `setup_bridge`, `setup_devlink_rate`, `setup_remote_vlans`, `setup_test_environment`, `measure_bandwidth`, `run_bandwidth_test`, `calculate_bandwidth_percentages`, `print_bandwidth_results`, `verify_total_bandwidth`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as setup_vf, setup_vlans_on_vf, get_vf_info, setup_bridge, setup_devlink_rate, setup_remote_vlans, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import json`
- `import os`
- `import subprocess`
- `import threading`
- `import time`
- `from lib.py import ksft_pr, ksft_run, ksft_exit`
- `from lib.py import KsftSkipEx, KsftFailEx, KsftXfailEx`
- `from lib.py import NetDrvEpEnv, DevlinkFamily`
- `from lib.py import NlError`
- `from lib.py import cmd, defer, ethtool, ip`
- `ip`
- `ethtool`
- `devlink`
- `tc`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: timing waits may hide races or create flakes; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
