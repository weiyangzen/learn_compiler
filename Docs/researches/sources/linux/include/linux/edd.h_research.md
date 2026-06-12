# Research: sources/linux/include/linux/edd.h

## Purpose
This header exposes BIOS Enhanced Disk Drive data collected during early x86 boot.

## Important APIs/data structures
- It includes `uapi/linux/edd.h` for the EDD structures.
- `extern struct edd edd` exposes the populated EDD table to kernel code when not assembling.

## Control flow
Early boot assembly populates boot parameters with BIOS INT 13h EDD data. Architecture setup transfers that data into the global `edd` structure, and firmware/EDD code uses it to identify BIOS boot disks.

## Dependencies
It depends on UAPI EDD definitions and excludes the C declaration under `__ASSEMBLY__`.

## Integration points
It integrates x86 boot-time BIOS disk enumeration with later firmware and block-device identification code.

## Risks
The comments note structure sizes are sensitive to boot assembly layout. EDD data is firmware-provided and may be absent or inaccurate. The global declaration must remain consistent with the UAPI structure.

## Test/build signals
Build coverage comes from firmware/EDD users and architecture boot code. Runtime signals include populated EDD entries on BIOS systems and correct boot-disk identification.
