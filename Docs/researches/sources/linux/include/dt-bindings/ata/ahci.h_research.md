# Research: sources/linux/include/dt-bindings/ata/ahci.h

## Purpose
Defines AHCI device-tree capability bit constants for host bus adapters and ports.

## Important APIs/Data Structures
HBA-level flags are `HBA_SSS` and `HBA_SMPS`; port-level flags include hot-plug capable, mechanical presence switch, cold presence detect, external SATA port, and FIS-based switching capable bits.

## Control Flow
DTS authors combine these bit constants in AHCI binding properties; AHCI platform code reads the resulting capability masks.

## Dependencies
Self-contained binding header with GPL/BSD dual license.

## Integration Points
Integrates AHCI DT descriptions with the generic AHCI capability model.

## Risks
Bits must match AHCI specification positions. Wrong flags can expose unsupported hotplug, power-management, or FIS-switching behavior.

## Test/Build Signals
Build signals are DTS preprocessing. Runtime signals include AHCI driver capability flags matching board wiring and controller support.
