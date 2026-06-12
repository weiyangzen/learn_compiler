# Research: sources/linux/include/linux/aer.h

## Purpose
This header defines PCIe Advanced Error Reporting severity values, TLP log structures, AER capability snapshots, and AER recovery/printing helpers.

## Important APIs/Data Structures
It defines severity constants for nonfatal, fatal, correctable, and DPC fatal errors. `struct pcie_tlp_log` stores logged TLP header/prefix DWORDs, length, and flit mode. `struct aer_capability_regs` mirrors key AER capability registers. APIs include status clearing, native ownership query, internal error unmasking, printing, CPER severity mapping, and recovery queueing.

## Control Flow
PCIe error paths capture AER registers into `aer_capability_regs`, print/log details, translate firmware CPER severity if needed, and queue recovery for the affected bus/device/function. Config-disabled helper stubs return conservative defaults.

## Dependencies
It depends on PCI device types, errno, integer types, and `CONFIG_PCIEAER`.

## Integration Points
PCIe port services, firmware-first error handling, DPC, and recovery code use these declarations.

## Risks
TLP log length and flit-prefix interpretation are PCIe spec sensitive. Native-versus-firmware ownership must be respected to avoid duplicate or missing recovery.

## Test/Build Signals
Signals include builds with and without `CONFIG_PCIEAER`, injected PCIe AER events, CPER handling, and device recovery queue behavior.
