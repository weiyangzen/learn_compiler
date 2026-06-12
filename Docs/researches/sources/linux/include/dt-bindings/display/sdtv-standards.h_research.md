# Research: sources/linux/include/dt-bindings/display/sdtv-standards.h

## Purpose
Defines SDTV standard bit masks for display bindings. The constants mirror V4L2 standard bits so device tree can describe supported PAL, NTSC, and SECAM modes and grouped 50/60 Hz capabilities.

## Important APIs/Data Structures
Exports individual `SDTV_STD_*` bits such as `SDTV_STD_PAL_B`, `SDTV_STD_NTSC_M`, and `SDTV_STD_SECAM_L`, plus aggregate masks `SDTV_STD_PAL`, `SDTV_STD_NTSC`, `SDTV_STD_SECAM`, `SDTV_STD_525_60`, and `SDTV_STD_625_50`.

## Control Flow
No executable flow. DTS or binding examples use the masks in properties; display/encoder drivers compare or combine the bitfields to decide which analog TV standards are supported.

## Dependencies
No includes. The key dependency is the documented requirement to keep these bit definitions synchronized with `V4L2_STD_*` values in the UAPI video header.

## Integration Points
Integrated by analog display encoder bindings and drivers that expose SDTV standard support to V4L2 or DRM-facing code. Aggregate masks simplify board descriptions that support whole families of standards.

## Risks
Divergence from V4L2 bit definitions would create subtle userspace/kernel mismatches. Aggregates omit or include specific variants intentionally, so hand-built masks must be reviewed against regional requirements.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime/test signals are correct advertised TV standards, mode validation for 525/60 and 625/50 groups, and no mismatch with V4L2 standard reporting.
