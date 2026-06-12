# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.h

## Purpose
This header declares the PPT registration entry point for SMU13.0.4-class APU parts. It provides the minimal external interface needed by SMU ASIC-selection code to bind the APU-oriented PPT operations implemented in `smu_v13_0_4_ppt.c`.

## Important APIs/Data Structures
- `smu_v13_0_4_set_ppt_funcs(struct smu_context *smu)` installs SMU13.0.4 PPT callbacks and mapping tables.
- No local structures are defined here; implementation-specific structures come from SMU13.0.4 PMFW and driver-interface headers.
- The implementation sets `smu->is_apu = true`, making this registration hook semantically important beyond simple function-table assignment.

## Control Flow
This file contains no executable flow. Control enters the implementation when the SMU core selects the SMU13.0.4 path and calls `smu_v13_0_4_set_ppt_funcs()`. Common SMU lifecycle code then dispatches through the installed `pptable_funcs`.

## Dependencies
The declaration assumes `struct smu_context` is already declared by the including source. It uses a standard include guard and no direct includes.

## Integration Points
- ASIC dispatch includes this header to bind the 13.0.4 APU PPT implementation.
- The implementation integrates with common helpers in `smu_v13_0.c` for firmware status, VBIOS boot values, VCN/JPEG controls, GFXOFF, IMU power-up, and OD table edits.
- The registration also selects a mailbox-control path: native 13.0.4 register indices for IP 13.0.4 and the shared SMU13 path otherwise.

## Risks
- Include-order dependency on `struct smu_context` can fail if the header is used outside normal SMU compilation units.
- Incorrect ASIC dispatch to this function would mark the SMU context as APU and install APU-specific mappings for the wrong device.
- Prototype drift between declaration and definition breaks the build.

## Test/Build Signals
- Build signal: successful compilation and linking of users that call `smu_v13_0_4_set_ppt_funcs`.
- Runtime signal: SMU13.0.4 hardware should initialize with `is_apu`, valid feature/table maps, metrics v2.1 reporting, and APU clock controls.
- Negative signal: missing APU metrics, invalid mailbox responses, or null PPT callbacks after ASIC selection indicate registration failure or wrong dispatch.
