# Research: sources/linux/tools/testing/selftests/vfio/scripts/setup.sh

## Purpose
Prepares PCI devices for VFIO selftests by disabling VFs, unbinding current drivers, setting `driver_override` to `vfio-pci`, and binding to vfio-pci.

## Important APIs/Data Structures
Uses helpers from `lib.sh`, records original driver and SR-IOV VF count under `DEVICES_DIR/<bdf>/`, and marks actions with files such as `driver`, `sriov_numvfs`, `driver_override`, and `vfio-pci`.

## Control Flow
With `set -e`, validates each BDF sysfs directory, exits early if already set up, creates state directory, saves/restores metadata, and performs sysfs writes in order.

## Dependencies
Depends on bash, PCI sysfs under `/sys/bus/pci`, vfio-pci driver availability, sufficient privileges for sysfs writes, and shared `lib.sh` where sourced.

## Integration Points
These scripts support VFIO selftest execution around real hardware by moving devices into and out of vfio-pci ownership and by passing prepared BDFs to tests.

## Risks
They alter live PCI device binding and SR-IOV state. Interrupted setup/cleanup can leave devices bound to vfio-pci or with driver_override set. Unquoted variable expansions assume BDF-safe values.

## Test/Build Signals
Setup prints sysfs writes and exits nonzero on failure; run exits 4 when no devices are prepared; cleanup removes state directories after restoration.
