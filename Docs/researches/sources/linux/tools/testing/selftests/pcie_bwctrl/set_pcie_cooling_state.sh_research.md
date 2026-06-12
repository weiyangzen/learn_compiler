# Research: sources/linux/tools/testing/selftests/pcie_bwctrl/set_pcie_cooling_state.sh

## Purpose
Finds a PCIe link-speed thermal cooling device and delegates speed-state validation to `set_pcie_speed.sh`.

## Important APIs/Data Structures
Key variables include `SYSFS`, `ksft_skip`, `skipmsg`, `PCIEPORTTYPE`, `pattern`, `testport`, and `sysfspcidev`. Functions include `prerequisite()`, `find_pcie_port()`, `find_sysfs_pci_dev()`, `usage()`, and `parse_arguments()`.

## Control Flow
The script parses an optional `-d` BDF filter, verifies root, sysfs, thermal cooling devices, and PCIe cooling-device types, picks the matching port with the largest `max_state - cur_state` delta, resolves the PCI device's `current_link_speed`, and runs `./set_pcie_speed.sh` with the cooling device and link-speed file.

## Dependencies
Requires root, mounted sysfs, thermal cooling device entries named `PCIe_Port_Link_Speed*`, PCI device `current_link_speed`, grep, awk, and the helper script in the current directory.

## Integration Points
This is the kselftest entry script for PCIe bandwidth control and maps thermal cooling devices back to PCI sysfs devices.

## Risks
The script uses `$UID`, unquoted sysfs globs, and live hardware state. Device naming must match `PCIe_Port_Link_Speed_<BDF>`. It skips rather than fails when prerequisites are missing.

## Test/Build Signals
Skip exits use kselftest code 4 with `skip all tests:` messages. Otherwise the exit status is the delegated helper's pass/fail status.
