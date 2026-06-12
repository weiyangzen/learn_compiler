# Research: sources/linux/include/linux/atmel-isc-media.h

## Purpose
This header defines custom V4L2 control IDs for Microchip/Atmel ISC media white-balance gain and offset controls.

## Important APIs and Data Structures
`enum atmel_isc_ctrl_id` defines eight controls starting at `V4L2_CID_USER_ATMEL_ISC_BASE`: R, B, GR, and GB gain controls, followed by R, B, GR, and GB offset controls.

## Control Flow
The comments document expected control clustering behavior: automatic white balance enables volatile read-only coefficient reporting, manual mode allows direct gain/offset configuration, and a one-shot white-balance button can update coefficients for later userspace persistence. The header itself only assigns IDs.

## Dependencies
The enum depends on `V4L2_CID_USER_ATMEL_ISC_BASE` being defined by V4L2 control headers included by users. No headers are included here directly.

## Integration Points
Atmel ISC camera drivers and userspace-facing V4L2 control registration use these IDs to expose per-Bayer-component gains and offsets.

## Risks
Because the header does not include the V4L2 definition, include order matters for direct users. Control IDs must remain stable for userspace ABI. Manual and auto control states must match the documented semantics in the driver implementation.

## Test and Build Signals
Build signals include ISC driver control registration resolving the base V4L2 ID. Runtime signals include the eight custom controls appearing, auto/manual clustering behavior, volatile reads in AWB mode, and persistence of manually restored coefficients.
