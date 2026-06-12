# Research: sources/linux/drivers/gpu/drm/radeon/sumod.h

## Purpose

`sumod.h` is the Sumo/Palm power-management register-definition header. It maps RCU and MMIO registers plus bit-field helpers for SMU messaging, graphics power gating, SCLK DPM, voltage control, deep sleep, thermal interrupts, boost/TDP registers, clock gating, and hardware revision detection used by the Sumo DPM and SMU code.

## Important APIs/Data Structures

- RCU registers define firmware version, power-gating sequences and controls, alternate VDDNB notification, LCLK scaling, M3 arbiter parameter ports, boost margins, throttle margins, and SCLK DPM TDP limit packing.
- SMU interrupt registers `GFX_INT_REQ` and `GFX_INT_STATUS` provide `INT_REQ`, `SERV_INDEX`, `INT_ACK`, and `INT_DONE` fields for service-message handshakes.
- SCLK DPM registers define F-state dividers/valid bits, target/current profile indices, force-state controls, thermal throttle fields, GNB slow flags, force NB P-state, bootup state, deep-sleep divider storage, and DPM enablement.
- Voltage and power-gating registers define CG/DPM voltage enable fields, ACPI voltage fields, dynamic power-down enablement, timing periods, and RCU power-gating stage fields.
- Thermal, clock-gating, boost, `HW_REV`, `DOUT_SCRATCH3`, and `GB_ADDR_CONFIG` macros provide supporting controls and status reads.

## Control Flow

The header has no executable flow. It is used by `sumo_dpm.c` and `sumo_smc.c` as the symbolic hardware map for ordered register sequences: configure power-gating timings, request SMU services, program DPM levels, enable voltage scaling and deep sleep, set thermal thresholds, configure boost/TDP, and poll current DPM state.

## Dependencies

`sumod.h` is standalone except for C preprocessor use. Its definitions assume callers have Radeon register access macros for direct MMIO and RCU register spaces. The bit fields align with Sumo/Palm hardware and the Sumo DPM logic in the companion C files.

## Integration Points

- `sumo_dpm.c` uses nearly every SCLK DPM, clock gating, voltage, thermal, deep-sleep, and power-gating field.
- `sumo_smc.c` uses RCU firmware, SMU interrupt, M3 arbiter, boost, and TDP registers.
- Radeon PM setup uses `HW_REV` to choose Palm power-gating behavior.
- Debug and query paths read `TARGET_AND_CURRENT_PROFILE_INDEX` to determine current DPM level.

## Risks

- Some RCU offsets intentionally overlap or have comments noting shared addresses; callers must use the correct access path and semantic context.
- Bit-field macros often lack value masking, so callers must pass values that fit the hardware field.
- Incorrect target/current index masks or DPM enable bits can make transition logic wait on the wrong condition.
- This header is tightly coupled to Sumo/Palm hardware; reusing it for other ASIC families would be unsafe.

## Test/Build Signals

- Compile coverage catches missing register names and field macros used by Sumo C files.
- Runtime evidence comes from successful DPM startup, SMU message completion, thermal interrupt setup, boost/TDP behavior, and correct current-profile reporting.
- GPU hangs, stuck DPM state, failed power gating, or missing SMU acknowledgments point to register-definition or sequencing issues involving this header.
