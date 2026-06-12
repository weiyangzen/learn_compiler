# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.h

## Purpose
This header defines the IPU6 ISYS CSI-2 receiver object, pad layout, virtual-channel limits, CSI timing coefficients, error descriptor shape, and public CSI2 helper APIs.

## Important APIs/data structures
Constants define 16 CSI2 virtual channels, one sink pad, eight source pads, pad indexes, and timing coefficients for clock/data lane termination and settle values. `struct ipu6_isys_csi2` embeds `struct ipu6_isys_subdev`, stores the parent ISYS, per-source videos, register base, accumulated receiver errors, lane count, and port index. `struct ipu6_isys_csi2_timing` stores computed timing values. `struct ipu6_csi2_error` describes error strings and whether an error is informational.

## Control flow
The header provides container macros used by subdev callbacks and declares lifecycle, event, error, link-frequency, and remote-frame-description helpers. Control flow is implemented in `ipu6-isys-csi2.c`.

## Dependencies
It includes Linux container helpers plus local ISYS subdev and video headers, and forward-declares media/V4L2 and ISYS types.

## Integration points
PHY implementations accept `struct ipu6_isys_csi2_timing` and CSI2 config values derived from this header. ISYS stream/video code uses the public helpers for SOF/EOF events and remote frame descriptors.

## Risks
Pad count and source stream assumptions must match ISYS subdev routing and firmware stream-source mapping. Timing coefficient constants must match hardware requirements for the CSI receiver. Accumulated errors are represented as a 32-bit mask, so error tables and IRQ masks must remain aligned.

## Test/build signals
Build signals include successful compilation of CSI2 and PHY files. Runtime signals include correct pad creation, stream routing across up to eight source pads, and PHY timing values being accepted by platform PHY code.
