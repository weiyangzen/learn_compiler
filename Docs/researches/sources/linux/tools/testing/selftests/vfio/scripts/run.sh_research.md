# Research: sources/linux/tools/testing/selftests/vfio/scripts/run.sh

## Purpose
Runs a supplied command with the set of devices previously prepared by the VFIO setup script.

## Important APIs/Data Structures
Reads BDF names from `DEVICES_DIR` and invokes `"$@" ${device_bdfs}`.

## Control Flow
If no prepared devices exist, prints a skip message and exits code 4; otherwise passes device BDFs to the requested test command.

## Dependencies
Depends on bash, PCI sysfs under `/sys/bus/pci`, vfio-pci driver availability, sufficient privileges for sysfs writes, and shared `lib.sh` where sourced.

## Integration Points
These scripts support VFIO selftest execution around real hardware by moving devices into and out of vfio-pci ownership and by passing prepared BDFs to tests.

## Risks
They alter live PCI device binding and SR-IOV state. Interrupted setup/cleanup can leave devices bound to vfio-pci or with driver_override set. Unquoted variable expansions assume BDF-safe values.

## Test/Build Signals
Setup prints sysfs writes and exits nonzero on failure; run exits 4 when no devices are prepared; cleanup removes state directories after restoration.
