# Research: sources/linux/tools/testing/selftests/drivers/net/gro.py

## Purpose
runs Generic Receive Offload conformance tests through the compiled `gro` helper across IPv4/IPv6, feature modes, queue isolation, and capacity cases.

## Important APIs/Data Structures
- Functions/classes: `_resolve_dmac`, `_write_defer_restore`, `_set_mtu_restore`, `_set_ethtool_feat`, `_get_queue_stats`, `_setup_isolated_queue`, `_setup_queue_count`, `_run_gro_bin`, `_setup`, `_gro_variants`, `test`, `_capacity_variants`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as _resolve_dmac, _write_defer_restore, _set_mtu_restore, _set_ethtool_feat, _get_queue_stats, _setup_isolated_queue, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import glob`
- `import os`
- `import re`
- `from lib.py import ksft_run, ksft_exit, ksft_pr`
- `from lib.py import NetDrvEpEnv, KsftXfailEx`
- `from lib.py import NetdevFamily, EthtoolFamily`
- `from lib.py import bkg, cmd, defer, ethtool, ip`
- `from lib.py import ksft_variants, KsftNamedVariant`
- `ip`
- `ethtool`
- `ping`

## Integration Points
Integrates with the broader networking selftest hierarchy and the helper binaries or libraries listed in the local Makefile.

## Risks
Top-level network selftest registration is sensitive to helper naming, generated YNL dependencies, and install lists; omitting a helper can make runtime tests fail after a successful build. Additional local risks: JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features.
