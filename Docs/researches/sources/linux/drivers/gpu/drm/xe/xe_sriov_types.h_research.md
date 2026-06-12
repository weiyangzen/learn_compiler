# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_types.h

## Purpose
Defines common SR-IOV identifiers and mode values shared by PF and VF code.

## Important APIs/Data Structures
`VFID(n)` represents one-based PCI VF identifiers, `PFID` aliases VFID zero, and `enum xe_sriov_mode` distinguishes none, PF, and VF operation.

## Control Flow
SR-IOV probing stores one of these mode values in device state; helpers and logging macros branch on it, while PF/VF APIs assert the expected mode.

## Dependencies
Depends only on build assertions.

## Integration Points
Included by generic, PF, VF, logging, sysfs, debugfs, and tile SR-IOV files.

## Risks
The enum intentionally avoids zero so early reads of uninitialized mode are more visible. Code must remember that VFs are one-based and PF is zero to avoid off-by-one metadata indexing.

## Test/Build Signals
Compile-time assertion verifies `XE_SRIOV_MODE_NONE` is nonzero. Runtime signals include correct PF/VF branch selection and VF array indexing.
