# Research: sources/linux/tools/testing/selftests/drivers/sdsi/sdsi.sh

## Purpose
Wrapper script for Intel SDSi driver pytest-based selftests.

## Important APIs/Data Structures
`python3`, Python `pytest` import check, `/sbin/modprobe -r intel_sdsi`, `/sbin/modprobe intel_sdsi`, and `python3 -m pytest sdsi_test.py`.

## Control Flow
The script skips when Python or pytest is unavailable, tries to remove `intel_sdsi` to establish a clean state, loads it again, runs the pytest file, and prints drivers/sdsi OK or FAIL.

## Dependencies
Requires root/module permissions, `intel_sdsi` module, Python 3, pytest, and hardware/auxiliary devices discoverable by the test.

## Integration Points
Provides the kselftest shell entry point for the Python SDSi checks.

## Risks
The initial module removal treats failure as skip, which can hide active-use or built-in-driver cases. It assumes the current working directory contains `sdsi_test.py`.

## Test/Build Signals
Exit 77 is skip, exit 1 is failure, and zero after pytest success is pass.
