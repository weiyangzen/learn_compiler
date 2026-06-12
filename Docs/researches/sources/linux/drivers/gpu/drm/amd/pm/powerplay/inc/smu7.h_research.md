# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7.h

## Purpose

`smu7.h` defines common SMU7 constants and firmware-visible structures for DPM limits, voltage-controller configuration, scratch-register bitfields, firmware headers, PID control, feature masks, handshake disables, and display configuration values.

## Important APIs/data structures

- Context IDs identify SMC and VBIOS contexts. The same two macros appear twice in the file.
- Maximum-level macros define voltage, graphics, memory, GIO, link, UVD, VCE, ACP, SAMU, and SMIO table sizes using `SMU__NUM_*` macros provided elsewhere.
- DPM direction macros define no-limit, no-up, go-down, and go-up states.
- `SCRATCH_B_*` shift/mask macros encode target/current indices for PCIe, UVD, VCE, ACP, and SAMU in a scratch register.
- Voltage regulator mapping macros define VDDC/VDDGFX/VDDCI/MVDD field masks and VR mapping values.
- `SMU7_PIDController` stores PID/integrator precision, windup limits, and maximum state fields.
- `SMU7_Firmware_Header` describes firmware image metadata and offsets to RTOS, soft registers, DPM/fan/CAC/MC/PM fuse/global tables.
- `enum DisplayConfig` enumerates power-down, DisplayPort, HDMI, and LVDS display configurations.

## Control flow

This header is declarative. Consumers decode scratch register fields using shift/mask macros, parse firmware headers at `SMU7_FIRMWARE_HEADER_LOCATION`, configure DPM/voltage/thermal feature masks, and interpret display configurations. PID controller data is passed to firmware or table code rather than executed by this header.

## Dependencies

The file uses packed layout and fixed-width integer types. It depends on external `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, and `SMU__NUM_PCIE_DPM_LEVELS` definitions, which are not defined in this file but are defined in variant headers such as `smu71.h`.

## Integration points

SMU7-generation ASIC headers and managers include this file for shared constants. Firmware loading code uses `SMU7_Firmware_Header`; DPM table code uses maximum-level and feature-mask constants; display and multimedia code use scratch index masks and display configuration values.

## Risks

Because several maximum-level macros depend on external `SMU__NUM_*` values, include order and variant selection are important. Duplicate context-ID macro definitions are benign if identical but indicate this header should be edited conservatively. The packed firmware header is ABI-sensitive, and any field layout change can break firmware table offset parsing. The code uses C++-style `//` comments inside a C header, which is accepted by kernel C dialects but relevant for external tooling.

## Test/build signals

Build signals include successful inclusion with a variant header that supplies required `SMU__NUM_*` macros. Runtime signals include firmware header parsing at `0x20000`, expected DPM level limits, correct scratch-register decoding, and successful use of feature/handshake masks during SMU7 initialization.
