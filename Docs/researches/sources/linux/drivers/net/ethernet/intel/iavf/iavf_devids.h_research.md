# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_devids.h

## Purpose
This header defines PCI device IDs recognized by the iavf VF driver. It is a small identity table fragment used by probe/device-id matching code elsewhere in the driver.

## Important APIs/Data Structures
- Defines include guard `_IAVF_DEVIDS_H_`.
- Device ID macros are `IAVF_DEV_ID_VF`, `IAVF_DEV_ID_VF_HV`, `IAVF_DEV_ID_ADAPTIVE_VF`, and `IAVF_DEV_ID_X722_VF`.

## Control Flow
- This file has no runtime control flow. The constants are consumed by PCI device-id tables and matching logic outside this file.

## Dependencies
- No includes are required; it provides numeric constants only.
- Depends semantically on PCI IDs assigned to Intel virtual-function devices.

## Integration Points
- Used by the iavf PCI driver table to bind the VF driver to supported devices.
- Supports both regular, Hyper-V, adaptive VF, and X722 VF device variants.

## Risks
- Incorrect values can prevent device probe or bind the driver to an unsupported device.
- Adding a new supported VF device requires updating matching tables as well as this header if a new macro is introduced.

## Test/Build Signals
- Build coverage is minimal and comes from files that include the header.
- Runtime validation is successful PCI probe/bind on devices with these IDs.
