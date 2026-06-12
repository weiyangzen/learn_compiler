# Research: sources/linux/tools/testing/selftests/pcie_bwctrl/set_pcie_speed.sh

## Purpose
Verifies that changing a PCIe link-speed cooling device state causes the corresponding PCI device's `current_link_speed` string to match the expected speed.

## Important APIs/Data Structures
Defines `PCIELINKSPEED[]`, `ksft_skip`, `retval`, `coolingdev`, `statefile`, `maxfile`, `linkspeedfile`, `oldstate`, and `maxstate`. The main helper is `set_state()`.

## Control Flow
The script reads the initial and maximum cooling states, installs an EXIT trap that restores the old state on skip, then iterates from `maxstate` down to `oldstate`. For each state it writes `cur_state`, waits one second, reads `current_link_speed`, and compares it with `PCIELINKSPEED[maxstate - state]`.

## Dependencies
Depends on sysfs write access, stable PCIe link retraining within one second, the cooling-device state convention, and expected speed strings from sysfs.

## Integration Points
Called by `set_pcie_cooling_state.sh` after that script locates the correct sysfs paths.

## Risks
The test changes live PCIe link speed and may be sensitive to hardware that cannot reach every advertised state or reports strings not covered by `PCIELINKSPEED[]`. The cleanup trap restores the old state only while active.

## Test/Build Signals
Prints `set_pcie_speed [PASS]` when every state maps to the expected speed, otherwise prints per-state mismatch messages and exits nonzero.
