# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu72.h

## Purpose
This header defines shared SMU72 firmware ABI constants and common packed structures used by SMU72 discrete power-management tables. It covers DPM level limits, scratch-register bit assignments, virtualization clock-gating masks, DTE/BAPM dimensions, PID and hysteresis controllers, voltage and power scoreboards, firmware headers, soft registers, clock-gating masks, voltage-regulator encoding, and clock-stretcher/CKS lookup tables.

## Important APIs/Data Structures
Key exported types include `SMU72_PIDController`, `SMU7_LocalDpmScoreboard`, `SMU_VoltageLevel`, `SMU7_VoltageScoreboard`, `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU72_SoftRegisters`, `SMU72_Firmware_Header`, `SMU7_Local_Cac_Table`, `SMU_ClockStretcherDataTable`, and `SMU_CKS_LOOKUPTable`. Important macros define maximum DPM levels, feature-enable masks, handshake-disable masks, `VRCONF_*` bit fields, and clock-stretcher setting fields.

## Control Flow
There is no C control flow. The header expresses firmware control state as scoreboards: DPM controllers track current/target levels, counters, force modes, callbacks, FPS state, and filtered clocks; voltage scoreboards track requested and target voltages for multiple clients; thermal and power scoreboards track clamp inputs and telemetry.

## Dependencies
The file depends on standard integer typedefs from the surrounding kernel include environment. It conditionally changes packing based on `SMC_MICROCODE` and changes DTE dimensions when `SMU__FUSION_ONLY` is defined. It is expected to be consumed by generation-specific headers such as `smu72_discrete.h`.

## Integration Points
`SMU72_Firmware_Header` provides offsets to firmware regions such as soft registers, DPM tables, fan tables, CAC tables, MC tables, fuse tables, globals, and clock-stretcher tables. Scratch masks integrate with firmware/driver state reporting for PCIe, UVD, VCE, ACP, and SAMU DPM indices. VR and clock-gating masks are consumed when building platform policy values.

## Risks
Many names use the `SMU7_` prefix despite being in an SMU72 header, so include ordering with neighboring SMU7x headers can create duplicate type or macro conflicts. Function pointers inside packed scoreboards are firmware-context details and should not be serialized as host pointers. The `sparesasfsdfd` field name is odd but part of the ABI shape. Any change to packing or mask values risks firmware incompatibility.

## Test/Build Signals
Build success should show that this header is included in isolation through its intended generation path without duplicate enum/type definitions. Runtime validation would involve firmware header parsing at `SMU72_FIRMWARE_HEADER_LOCATION`, correct DPM masks in soft registers, valid voltage requests, and stable thermal/power scoreboards under load.
