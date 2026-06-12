# Research: sources/linux/tools/testing/selftests/vfio/scripts/lib.sh

## Purpose
Shared shell helpers for VFIO setup/run/cleanup scripts.

## Important APIs/Data Structures
Defines `DEVICES_DIR`, `write_to`, `get_driver`, `bind`, `unbind`, `set_sriov_numvfs`, `get_sriov_numvfs`, `set_driver_override`, and `clear_driver_override`.

## Control Flow
Helpers read/write sysfs PCI driver binding, SR-IOV, and driver_override files, printing writes before executing them.

## Dependencies
Depends on bash, PCI sysfs under `/sys/bus/pci`, vfio-pci driver availability, sufficient privileges for sysfs writes, and shared `lib.sh` where sourced.

## Integration Points
These scripts support VFIO selftest execution around real hardware by moving devices into and out of vfio-pci ownership and by passing prepared BDFs to tests.

## Risks
They alter live PCI device binding and SR-IOV state. Interrupted setup/cleanup can leave devices bound to vfio-pci or with driver_override set. Unquoted variable expansions assume BDF-safe values.

## Test/Build Signals
Setup prints sysfs writes and exits nonzero on failure; run exits 4 when no devices are prepared; cleanup removes state directories after restoration.
