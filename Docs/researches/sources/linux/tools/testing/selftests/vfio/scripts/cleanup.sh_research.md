# Research: sources/linux/tools/testing/selftests/vfio/scripts/cleanup.sh

## Purpose
Restores PCI devices modified by VFIO selftest setup.

## Important APIs/Data Structures
Uses `lib.sh` helpers, per-device state files under `DEVICES_DIR`, and functions `cleanup_devices` and `main`.

## Control Flow
For each device, unbinds vfio-pci if marked, clears driver_override, rebinds the saved original driver if present, restores saved SR-IOV VF count if present, removes state directory, and removes top-level state when cleaning all devices.

## Dependencies
Depends on bash, PCI sysfs under `/sys/bus/pci`, vfio-pci driver availability, sufficient privileges for sysfs writes, and shared `lib.sh` where sourced.

## Integration Points
These scripts support VFIO selftest execution around real hardware by moving devices into and out of vfio-pci ownership and by passing prepared BDFs to tests.

## Risks
They alter live PCI device binding and SR-IOV state. Interrupted setup/cleanup can leave devices bound to vfio-pci or with driver_override set. Unquoted variable expansions assume BDF-safe values.

## Test/Build Signals
Setup prints sysfs writes and exits nonzero on failure; run exits 4 when no devices are prepared; cleanup removes state directories after restoration.
