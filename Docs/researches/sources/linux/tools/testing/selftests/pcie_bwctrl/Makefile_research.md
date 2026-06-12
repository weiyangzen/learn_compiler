# Research: sources/linux/tools/testing/selftests/pcie_bwctrl/Makefile

## Purpose
Registers the PCIe bandwidth-control selftest scripts with kselftest.

## Important APIs/Data Structures
Declares `TEST_PROGS = set_pcie_cooling_state.sh` and `TEST_FILES = set_pcie_speed.sh`, then includes `../lib.mk`.

## Control Flow
The kselftest framework runs the main script and installs the helper script beside it.

## Dependencies
Depends on shell scripts, kselftest `lib.mk`, sysfs thermal cooling devices, and PCIe link-speed sysfs files at runtime.

## Integration Points
Connects PCIe bandwidth-control thermal cooling tests to kselftest execution.

## Risks
The Makefile is simple; most risk is in runtime environment discovery by the scripts. The helper must be present in the run directory because the main script executes `./set_pcie_speed.sh`.

## Test/Build Signals
Kselftest sees one executable script test and one supporting file. Runtime pass/fail/skip is emitted by `set_pcie_cooling_state.sh`.
