# Research: sources/linux/tools/testing/selftests/drivers/net/hds.py

## Purpose
tests header/data split configuration through ethtool netlink and legacy ioctl paths, including threshold bounds and interactions with XDP.

## Important APIs/Data Structures
- Functions/classes: `_get_hds_mode`, `_xdp_onoff`, `_ioctl_ringparam_modify`, `get_hds`, `get_hds_thresh`, `_hds_reset`, `_defer_reset_hds`, `set_hds_enable`, `set_hds_disable`, `set_hds_thresh_zero`, `set_hds_thresh_random`, `set_hds_thresh_max`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as _get_hds_mode, _xdp_onoff, _ioctl_ringparam_modify, get_hds, get_hds_thresh, _hds_reset, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import errno`
- `import os`
- `import random`
- `from typing import Union`
- `from lib.py import ksft_run, ksft_exit, ksft_eq, ksft_raises, KsftSkipEx`
- `from lib.py import CmdExitFailure, EthtoolFamily, NlError`
- `from lib.py import NetDrvEnv`
- `from lib.py import defer, ethtool, ip`
- `ip`
- `ethtool`
- `ping`

## Integration Points
Integrates with the broader networking selftest hierarchy and the helper binaries or libraries listed in the local Makefile.

## Risks
Top-level network selftest registration is sensitive to helper naming, generated YNL dependencies, and install lists; omitting a helper can make runtime tests fail after a successful build.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
