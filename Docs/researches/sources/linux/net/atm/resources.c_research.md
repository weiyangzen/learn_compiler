# Research: sources/linux/net/atm/resources.c

## Purpose
`resources.c` manages global ATM device resources. It allocates, registers, looks up, deregisters, lists, and ioctls `struct atm_dev` instances, and exposes seq iteration helpers for procfs.

## Important APIs/Data Structures
The global registry is `atm_devs` protected by `atm_dev_mutex`. Public APIs include `atm_dev_lookup`, `atm_dev_register`, `atm_dev_deregister`, `atm_getnames`, `atm_dev_ioctl`, and proc seq helpers. Important state includes device numbers, ops, flags, refcount, local/LECS address lists, stats, link rate, ESI, and CI range.

## Control Flow
`atm_dev_register` allocates a device, assigns a requested or free number, initializes ops/stats/refcount, registers proc and sysfs, then appends to `atm_devs`. `atm_dev_deregister` marks the device removed, removes it from the list, releases VCCs, unregisters sysfs/proc, and drops the ref. `atm_getnames` snapshots device numbers into a user buffer. `atm_dev_ioctl` resolves the device, handles common ATM interface commands, delegates address operations, and falls back to driver `ioctl` or `compat_ioctl`.

## Dependencies
The file depends on ATM device definitions, SONET ioctls, capabilities, address registry helpers from `addr.h`, common VCC release from `common.h`, proc registration from `resources.h`, and sysfs registration functions.

## Integration Points
ATM drivers register/deregister devices through this file. `common.c` uses `atm_dev_lookup` during VCC connect. `ioctl.c` calls `atm_getnames` and `atm_dev_ioctl`. `proc.c` uses the seq helpers to show `/proc/net/atm/devices`.

## Risks
Device deregistration ordering matters: VCCs must be asynchronously released before the number can be reused. User ioctl paths must validate buffer lengths and capabilities, especially for address mutation, stats reset, loopback, and SONET control. `atm_dev_register` uses proc then sysfs registration, so rollback must keep refs balanced.

## Test/Build Signals
Build signals include exported symbol availability for ATM drivers. Runtime signals include registering multiple devices with unique/autoselected numbers, `ATM_GETNAMES`, stats fetch/reset, ESI and address ioctls, device unregister releasing active VCCs with `EPIPE`, and no stale proc/sysfs entries.
