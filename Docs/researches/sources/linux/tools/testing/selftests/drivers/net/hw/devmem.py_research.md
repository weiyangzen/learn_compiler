# Research: sources/linux/tools/testing/selftests/drivers/net/hw/devmem.py

## Purpose
checks TCP device-memory support by coordinating `ncdevmem`, devmem receive/transmit paths, chunk sizing, and header/data split variants.

## Important APIs/Data Structures
- Functions/classes: `require_devmem`, `check_rx`, `check_tx`, `check_tx_chunks`, `check_rx_hds`, `main`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as require_devmem, check_rx, check_tx, check_tx_chunks, check_rx_hds, main, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `from os import path`
- `from lib.py import ksft_run, ksft_exit`
- `from lib.py import ksft_eq, KsftSkipEx`
- `from lib.py import NetDrvEpEnv`
- `from lib.py import bkg, cmd, rand_port, wait_port_listen`
- `from lib.py import ksft_disruptive`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
