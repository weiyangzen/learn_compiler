# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_types.h

## Purpose
This public kernel type header defines host configuration for YUV and Bayer anti-aliasing.

## Important APIs/Data Structures
`struct ia_css_aa_config` has one `u16 strength` field documented as u0.13 in range `[0,8191]`, with `0` as default/ineffective.

## Control Flow
No implementation exists. The struct is carried through `ia_css_isp_config` and copied into generated ISP parameters.

## Dependencies
The file is self-contained aside from fixed-width type expectations available through broader include chains.

## Integration Points
`ia_css_types.h` exposes this config in the global CSS API, and AA parameter processing consumes it.

## Risks
The same struct is used for YUV AA and Bayer AA, so callers must know which ISP block is active. Range violations are not validated here.

## Test/Build Signals
Build validates public type usage. Runtime signals are filter strength effects in binaries with AA/BAA support.
