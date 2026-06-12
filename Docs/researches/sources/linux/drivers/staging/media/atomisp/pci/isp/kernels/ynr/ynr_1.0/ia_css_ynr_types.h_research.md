# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr_types.h

## Purpose
Declares public CSS API configuration for BNR/YNR/CNR noise reduction and YEE sharpening.

## Important APIs/Data Structures
`struct ia_css_nr_config` contains BNR gain, YNR gain, direction sensitivity, and Cb/Cr thresholds. `struct ia_css_ee_config` contains sharpen gain, edge/noise threshold, and detail gain. `struct ia_css_yee_config` aggregates NR plus EE.

## Control Flow
No executable flow. Values are passed from API users to host encoders.

## Dependencies
Uses CSS fixed-point typedefs such as `ia_css_u0_16`, `ia_css_u5_11`, and `ia_css_u8_8`.

## Integration Points
Consumed by YNR/YEE host encoding and public pipe configuration.

## Risks
The same NR config serves multiple blocks, so changing one field can affect BNR, YNR, and CNR behavior. Fixed-point scale misunderstandings can over-sharpen or suppress detail.

## Test/Build Signals
Compile validates fixed-point typedef visibility. Image tests should cover noise reduction and sharpening interactions.
