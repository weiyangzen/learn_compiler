# Research: sources/linux/drivers/rapidio/rio.h

## Purpose
`rio.h` is the private RapidIO core header shared by the files in this driver subtree. It declares internal helpers for feature discovery, device locking, routing, net/device lifecycle, scan registration, sysfs groups, and destination ID packing.

## Important APIs/Data Structures
- Constants: `RIO_MAX_CHK_RETRY` and `RIO_MPORT_ANY`.
- Internal helper declarations for EFB/physical-layer feature discovery, device access checks, host locks, route operations, port lockout, component-tag lookup, net/device registration, RX/TX port enabling, scan registration, and mport scanning.
- External sysfs group arrays: `rio_dev_groups[]`, `rio_bus_groups[]`, and `rio_mport_groups[]`.
- Macros `RIO_GET_DID(size, x)` and `RIO_SET_DID(size, x)` encode/decode 8-bit versus 16-bit RapidIO destination IDs based on system size.

## Control Flow
- This header does not implement runtime flow, but it defines the internal call graph between `rio.c`, `rio-scan.c`, `rio-sysfs.c`, and switch drivers.
- Destination ID macros are used during local/remote DID reads and writes in enumeration and core helpers.

## Dependencies
- Includes Linux device/list infrastructure and public RapidIO definitions from `<linux/rio.h>`.
- Assumes the implementation files provide the declared symbols.

## Integration Points
- `rio-scan.c` uses nearly every lifecycle, route, lock, and feature helper declared here.
- `rio-sysfs.c` publishes sysfs groups declared here to the core bus/class setup.
- Switch drivers include it to access route and lock helpers and shared RapidIO internals.

## Risks
- The private declarations are not type-isolated from public RapidIO structures, so signature drift must be synchronized manually across implementation files.
- Incorrect use of `RIO_GET_DID`/`RIO_SET_DID` can misprogram 8-bit versus 16-bit fabrics.
- `RIO_MPORT_ANY` is a negative sentinel and must not be confused with an unsigned mport id.

## Test/Build Signals
- Compile failures in any RapidIO core or switch file quickly reveal mismatched declarations.
- Destination ID macro behavior is indirectly tested by enumeration/discovery on both small and large RapidIO systems.
