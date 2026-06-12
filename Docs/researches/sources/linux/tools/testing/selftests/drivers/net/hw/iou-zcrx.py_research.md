# Research: sources/linux/tools/testing/selftests/drivers/net/hw/iou-zcrx.py

## Purpose
drives io_uring zero-copy receive tests, configuring queues, RSS contexts, flow rules, memory-provider state, and helper execution variants.

## Important APIs/Data Structures
- Functions/classes: `mp_clear_wait`, `create_rss_ctx`, `set_flow_rule`, `set_flow_rule_rss`, `single`, `rss`, `test_zcrx`, `test_zcrx_oneshot`, `test_zcrx_large_chunks`, `main`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as mp_clear_wait, create_rss_ctx, set_flow_rule, set_flow_rule_rss, single, rss, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import re`
- `import time`
- `from os import path`
- `from lib.py import ksft_run, ksft_exit, KsftSkipEx, ksft_variants, KsftNamedVariant`
- `from lib.py import NetDrvEpEnv`
- `from lib.py import bkg, cmd, defer, ethtool, rand_port, wait_port_listen`
- `from lib.py import EthtoolFamily, NetdevFamily`
- `ethtool`
- `io_uring`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: timing waits may hide races or create flakes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
