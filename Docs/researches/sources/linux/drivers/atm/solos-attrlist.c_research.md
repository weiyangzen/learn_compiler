# Research: sources/linux/drivers/atm/solos-attrlist.c

## Purpose

`solos-attrlist.c` is not a standalone driver source file; it is a macro-driven attribute inventory included twice by `solos-pci.c`. Its purpose is to declare the large set of Solos DSL parameter sysfs attributes once and let the including file expand that list into both `DEVICE_ATTR` definitions and attribute-pointer tables.

## Important APIs And Data Structures

- The file is a flat list of `SOLOS_ATTR_RO(...)` and `SOLOS_ATTR_RW(...)` macro invocations.
- Read-only entries cover status and telemetry such as `DriverVersion`, `FirmwareVersion`, `Connected`, `TxBitRate`, `RxBitRate`, `LocalSNRMargin`, `RemoteLineAttn`, `ProfileStatus`, and `TotalRxBlocks`.
- Read/write entries cover configuration and control operations such as `Action`, `ActivateLine`, `HostControl`, `AutoStart`, `Failsafe`, `Retrain`, `Defaults`, `LineMode`, and SNR-margin controls.

## Control Flow

There is no direct runtime control flow in this file. The effective behavior comes from how `solos-pci.c` defines `SOLOS_ATTR_RO` and `SOLOS_ATTR_RW` around each inclusion:

1. First inclusion expands the list into actual `DEVICE_ATTR` declarations.
2. Second inclusion expands the same list into pointers stored in `solos_attrs[]` for sysfs group registration.

## Dependencies

- Depends entirely on macro definitions supplied by `solos-pci.c`.
- Depends on `solos_param_show()` and `solos_param_store()` in `solos-pci.c`, because the generated attributes route to those handlers.

## Integration Points

- Forms the parameter namespace exposed under each Solos ATM device's `parameters` sysfs group.
- Keeps the attribute declaration list and the sysfs group membership list synchronized by construction.

## Risks

- Because the file is included textually, it is sensitive to macro context and cannot be compiled or validated independently.
- Attribute naming is part of the userspace ABI for Solos management; renaming entries would break existing tooling.
- The large attribute surface amplifies the impact of bugs in the shared `solos_param_show()` and `solos_param_store()` handlers.

## Test/Build Signals

- Build success depends on both inclusion contexts in `solos-pci.c` remaining valid.
- Runtime validation is sysfs enumeration of the `parameters` group and successful read/write round-trips for representative attributes.
