# Research: sources/linux/include/uapi/linux/atmioc.h

## Purpose
`atmioc.h` allocates ioctl number ranges for ATM common, PHY-specific, SAR-specific, interface, backend, CLIP, LANE, MPOA, and special-purpose controls.

## Important APIs/Data Structures
The header defines range bases and ends such as `ATMIOC_PHYCOM`, `ATMIOC_PHYTYP`, `ATMIOC_PHYPRV`, `ATMIOC_SARCOM`, `ATMIOC_SARPRV`, `ATMIOC_ITF`, `ATMIOC_BACKEND`, `ATMIOC_AREQUIPA`, `ATMIOC_LANE`, `ATMIOC_MPOA`, `ATMIOC_CLIP`, and `ATMIOC_SPECIAL`.

## Control Flow
Other ATM headers compose ioctl values by adding offsets within these ranges and encoding them with `_IO`, `_IOW`, or `_IOWR`.

## Dependencies
The file includes `asm/ioctl.h` for ioctl encoding primitives.

## Integration Points
It is shared by the ATM core ABI, driver-private headers, backend interfaces, CLIP, LANE, MPOA, and signaling control definitions.

## Risks
Range collisions would break ioctl dispatch. New ATM ioctls must respect allocated subranges and existing driver-private assignments.

## Test/Build Signals
Signals include compile coverage for all dependent ATM headers and ioctl-number regression tests to detect collisions or accidental renumbering.
