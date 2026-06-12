# Research: sources/linux/tools/testing/selftests/net/lib/py/consts.py

## Purpose
`consts.py` centralizes path constants used by Python networking selftests to locate the selftest directory, the kernel source tree, and the main test name for TAP output.

## Important APIs/Data Structures
- `KSFT_DIR` resolves to the `tools/testing/selftests` directory relative to the Python helper file.
- `KSRC` resolves to the kernel source root relative to the helper file.
- `KSFT_MAIN_NAME` is the current script basename without suffix.

## Control Flow
All values are computed at import time using `Path(__file__)` and `sys.argv[0]`.

## Dependencies
It depends on Python `pathlib` and `sys`, plus the expected in-tree or installed directory layout.

## Integration Points
`ksft.py` uses `KSFT_MAIN_NAME` for KTAP result names. `ynl.py` uses `KSFT_DIR` and `KSRC` to choose installed versus in-tree YNL paths.

## Risks
Path computation is layout-sensitive. Relocating the package without preserving the expected relative structure can point `KSRC` or `KSFT_DIR` at the wrong directory.

## Test/Build Signals
Import success and correct YNL/spec discovery in `ynl.py` are the practical signals that these constants resolve correctly.
