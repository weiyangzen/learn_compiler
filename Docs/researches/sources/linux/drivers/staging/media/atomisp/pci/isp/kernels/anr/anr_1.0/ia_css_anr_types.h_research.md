# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_types.h

## Purpose
This public type header defines Advanced Noise Reduction v1 configuration.

## Important APIs/Data Structures
It defines `ANR_BPP`, `ANR_ELEMENT_BITS`, and `struct ia_css_anr_config` with scalar `threshold`, a 4x4x4 thresholds array, and three factors.

## Control Flow
No code executes. The config is stored in `ia_css_isp_parameters` and encoded by ANR host code.

## Dependencies
It includes Linux `math.h` for `round_up()`.

## Integration Points
`ia_css_types.h` exposes ANR config through `struct ia_css_isp_config`, and ANR host code uses the type for defaulting and encoding.

## Risks
The public arrays are not currently encoded by `ia_css_anr_encode()`, so API users may expect controls that firmware does not receive. DMA bit-size macros must match low-light pipeline assumptions.

## Test/Build Signals
Build validates `round_up()` availability. Runtime validation requires ANR/lower-light pipeline image quality tests.
