# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_output_7a1000.c

## Purpose
Implements LS7A1000 output setup for two DVO/DPI-style display pipes with transparent external encoders and optional DDC probing.

## Important APIs/Data Structures
Key API is `ls7a1000_output_init()`. Static connector helpers provide EDID/no-EDID modes, best encoder selection, and DDC-based detection. Encoder reset callbacks program DVO configuration registers for pipe 0 and pipe 1.

## Control Flow
Output init creates a TMDS encoder, assigns `possible_crtcs`, creates a DPI connector with DDC, adds helpers, attaches connector to encoder, enables connect/disconnect polling, and disallows interlace/doublescan. Reset callbacks write DVO PHY bits needed after S3/resume.

## Dependencies
Depends on DRM atomic connector helpers, EDID/probe helpers, central Loongson state, output header, and DVO register constants.

## Integration Points
Called through `ls7a1000_kms_funcs.output_init` during display pipe construction. DDC adapters are created by `lsdc_i2c.c` before this function runs.

## Risks
The implementation assumes transparent external encoders and does not model bridge chips. Without DDC it exposes generic no-EDID modes up to 1920x1200 with 1024x768 preferred, which may not match all panels.

## Test/Build Signals
Build signal is successful creation of LS7A1000 KMS outputs. Runtime signals include connector detection through DDC, mode listing, and DVO registers programmed on reset.
