# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_rsz.h

## Purpose
Defines MDP3 RSZ/PRZ register offsets and masks for resize enable, controls, input/output image sizes, coefficient steps, luma/chroma offsets, and extra control.

## Important APIs/Data Structures
Constants include `PRZ_ENABLE`, `PRZ_CONTROL_1`, `PRZ_CONTROL_2`, `PRZ_INPUT_IMAGE`, `PRZ_OUTPUT_IMAGE`, coefficient-step registers, luma/chroma integer/subpixel offsets, and `RSZ_ETC_CONTROL`.

## Control Flow
No executable flow exists. RSZ ops reset/enable, optionally bypass, program scale coefficients, program tile offsets, coordinate merge paths, and undo small-sample DCM workarounds.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c`, used in command queues for resize components.

## Risks
Scaler coefficient and subpixel masks directly affect image quality and geometry. Platform-specific workarounds rely on correct control bits.

## Test/Build Signals
Scaling up/down, bypass, rotated output, small-sample, and merge-assisted resize tests validate this map.
