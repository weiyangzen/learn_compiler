# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h

## Purpose
This header defines the MMIO register offsets and bit fields for the Analogix DP core register block. It is consumed by `analogix_dp_reg.c` to implement hardware programming primitives.

## Important APIs/Data Structures
- The file is macro-only and has no functions or structs.
- Offset groups cover reset/function enable, video controls, PLL/power, InfoFrame/PSR SDP registers, lane map, analog tuning, AUX retry/control/data, interrupts/masks, system control, link bandwidth/lane/training registers, M/N registers, PHY control, SOC general control, and CRC control.
- Bit fields cover active-low function enables, video format, PSR frame update/CRC selection, lane remapping, analog tuning values, interrupt causes, HPD status, enhanced mode, training pattern selection, PHY power-down, AUX status codes, AUX command encoding, audio/video mode selection, packet-send controls, and PSR CRC.

## Control Flow
The header has no direct flow. Its constants drive the sequencing in `analogix_dp_reg.c`: reset writes, interrupt clearing/masking, AUX command setup, training-pattern changes, analog power transitions, and video/PSR packet programming.

## Dependencies
- No external C symbols are declared.
- Assumes inclusion in kernel C files that provide standard integer and bit-operation context.

## Integration Points
- Included by `analogix_dp_core.c` and `analogix_dp_reg.c`, though the register implementation is the primary consumer.
- Encodes the hardware ABI used by platform-specific Analogix DP users through the common core.
- AUX status and command macros map DRM DP AUX message semantics to MMIO register values.

## Risks
- Register offsets and masks are hardware-critical; incorrect values can break link training, power, or AUX.
- Some bits have Rockchip-specific aliases, so code must select the right register/mask combination.
- Macro-only design provides no type checking for register width, active-low semantics, or allowed enum values.

## Test/Build Signals
- Compile failures reveal missing constants used by the register layer.
- Functional validation requires successful reset/resume, HPD, AUX, link training, video stream enable, and PSR behavior on hardware.
