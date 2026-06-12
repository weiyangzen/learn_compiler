# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/__init__.py

## Purpose
This module is the import facade for driver network selftests. It locates the generic `tools/testing/selftests/net/lib/py` package, re-exports common kselftest, command, netlink, BPF, and namespace helpers, then adds driver-specific environment and traffic helper classes.

## Important APIs and Data Structures
`KSFT_DIR` points four directories upward to the selftests root and is appended to `sys.path`. The module imports and exposes `NetNS`, `NetdevSimDev`, netlink families, command wrappers, assertion helpers, BPF map helpers, `NetDrvEnv`, `NetDrvEpEnv`, `NetDrvContEnv`, `GenerateTraffic`, `Remote`, and `Iperf3Runner` through `__all__`.

## Control Flow
The file performs all setup at import time. If the generic `net` library cannot be imported, it prints an explanatory message and exits with status 4, matching kselftest skip/error style for missing harness dependencies.

## Dependencies
It depends on the kernel selftests directory layout and the generic net Python library being present relative to this file. Driver test modules import from `lib.py`, so this facade must import cleanly before individual tests can run.

## Integration Points
Every Python file in this work item imports kselftest helpers through this module. It hides the split between generic net helpers and driver-specific wrappers from test authors.

## Risks
Import-time exit makes failures straightforward but coarse-grained. Duplicate `ksft_not_none` appears in `__all__`, which is harmless but indicates the list is maintained manually. Layout changes in the selftests tree can break `KSFT_DIR` resolution.

## Test and Build Signals
Successful import is the main signal. Missing generic net library prints `Failed importing` and exits 4. There is no standalone build step.
