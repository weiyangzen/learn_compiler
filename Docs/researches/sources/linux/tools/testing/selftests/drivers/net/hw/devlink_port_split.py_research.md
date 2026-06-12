# Research: sources/linux/tools/testing/selftests/drivers/net/hw/devlink_port_split.py

## Purpose
exercises devlink port split and unsplit operations, validating lane accounting and devlink-reported port state before and after each operation.

## Important APIs/Data Structures
- Functions/classes: `run_command`, `get_max_lanes`, `get_split_ability`, `split`, `unsplit`, `exists`, `exists_and_lanes`, `test`, `create_split_group`, `split_unsplittable_port`, `split_splittable_port`, `validate_devlink_output`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as run_command, get_max_lanes, get_split_ability, split, unsplit, exists, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `from subprocess import PIPE, Popen`
- `import json`
- `import time`
- `import argparse`
- `import collections`
- `import sys`
- `devlink`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
