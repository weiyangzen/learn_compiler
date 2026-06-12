# Research: sources/linux/tools/testing/selftests/drivers/net/hw/lib/py/__init__.py

## Purpose
re-exports the generic networking Python selftest helpers from a hardware-test-local import root and prepends the common selftest library path.

## Important APIs/Data Structures
- This file is intentionally small; its main API surface is the script or Makefile entry point consumed by the kselftest harness.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as helper functions, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import sys`
- `from pathlib import Path`
- `ethtool`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
