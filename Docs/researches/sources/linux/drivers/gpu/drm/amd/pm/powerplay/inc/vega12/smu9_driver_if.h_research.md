# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/vega12/smu9_driver_if.h

## Purpose

`vega12/smu9_driver_if.h` defines the Vega12-specific SMU9 driver-interface ABI. It is newer and broader than the generic `inc/smu9_driver_if.h`: it raises `SMU9_DRIVER_IF_VERSION` to `0x10`, expands GFXCLK DPM levels to 16, separates VCLK/DCLK/ECLK/display clock domains, adds feature masks, DPM override flags, metrics/config/overdrive/activity-monitor tables, and uses frequency/voltage-oriented DPM descriptors rather than the earlier PLL-heavy layout.

The file is a firmware-facing structure and constant contract. It does not implement code.

## Important APIs and Data Structures

Important constants:

- DPM counts for GFXCLK, VCLK, DCLK, ECLK, MP0CLK, UCLK, SOCCLK, DCEFCLK, DISPCLK, PIXCLK, PHYCLK, and link levels.
- Feature bit and mask definitions for DPM domains, ULV, deep sleep, PPT/TDC/thermal, RM, ACDC, VR hot, FW CTF, LED, fan control, GFX EDC, GFXOFF, CG, and ACG.
- DPM override flags for PID disabling and clock/voltage links between UVD/VCE/GFXCLK, SOCCLK, and UCLK.
- VR mapping and PSI phase-shedding masks.
- Throttler status bit positions.
- Workload bits for default, fullscreen 3D, power saving, video, VR, compute, and custom modes.
- Table IDs from `TABLE_PPTABLE` through `TABLE_OVERDRIVE`, with `TABLE_COUNT` equal to 10.

Important structures:

- `QuadraticInt_t`, `LinearInt_t`, and `DroopInt_t` store firmware equations.
- `PPCLK_e` enumerates firmware clock domains.
- `DpmDescriptor_t` describes a DPM domain's voltage mode, discrete-level behavior, clock conversion, and SS curve.
- `PPTable_t` is the packed platform table. It includes version, `FeaturesToRun[2]`, AC/DC power limits, thermal limits, ULV offsets, voltage bounds, DPM descriptors, frequency tables, DC-mode max frequencies, MP0 levels, GFX clock controls, UCLK/link tables, TDPM, fan settings, AVFS/BTC/aging equations, debug overrides, I2C/sensor wiring, VR mappings, telemetry current/offsets, GPIO/LED settings, spread-spectrum settings, and board/MMHUB reserved padding.
- `DriverSmuConfig_t` stores low-pass filter tau values for clock/activity averages.
- `OverDriveTable_t` stores editable GFX/UCLK/fan/temperature limits and voltage offsets.
- `SmuMetrics_t` returns current clocks, average clocks/activity, voltage offsets, socket power, temperatures, throttler status, and link DPM level.
- `Watermarks_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, and `DpmActivityMonitorCoeffInt_t` define runtime tables for display watermarks, AVFS diagnostics/overrides, and activity monitor coefficients.

## Control Flow

The header defines data consumed by mailbox/table-transfer flows:

1. Driver builds a `PPTable_t` with board limits, feature masks, DPM descriptors, clock tables, fan policy, and voltage/telemetry data.
2. Driver transfers the PP table using the Vega12 PPSMC table-transfer messages.
3. Additional runtime tables such as watermarks, driver config, activity monitor coefficients, metrics, and overdrive are transferred or queried by `TABLE_*` ID.
4. Firmware uses feature masks and DPM descriptors to run enabled algorithms and expose metrics back through `SmuMetrics_t`.

Compared with the older generic SMU9 header, control is more feature-mask and frequency-table oriented. Clock-domain APIs can address clocks through `PPCLK_e` and message parameters rather than fixed per-domain index messages.

## Dependencies

The file depends on fixed-width integer and floating-point C types. It uses `#pragma pack(push, 1)` for `PPTable_t`.

It is coupled to Vega12 SMU firmware with driver-interface version `0x10` and `PPTABLE_V12_SMU_VERSION`. The feature bits, table IDs, DPM counts, and structure layouts must match firmware exactly.

It also pairs with `vega12_ppsmc.h`, which defines the mailbox message IDs used to set feature masks, transfer tables, query DPM frequencies, and control runtime policy.

## Integration Points

The main integration point is the Vega12 SMU manager that allocates table buffers, populates these structures, and transfers them to/from SMU firmware.

PowerPlay table and board-info parsing integrate through `PPTable_t`. Runtime sensors integrate through `SmuMetrics_t`. User OverDrive settings integrate through `OverDriveTable_t`. Display code integrates through `Watermarks_t`. Workload/profile policy integrates through workload bits and activity monitor coefficients.

Feature control integrates through the two-word feature masks and the corresponding Vega12 PPSMC messages for low/high allowed, enabled, and disabled feature masks.

## Risks

This is a packed firmware ABI. Any field movement or type change requires a version bump and firmware coordination.

The table uses many fixed-size arrays. Producer code must not use generic SMU9 DPM counts for Vega12 because GFXCLK and several clock domains differ from the older header.

Feature masks are only 32 bits in this file, while message APIs split low/high masks. Callers must keep feature indexing consistent with firmware expectations and not assume unsupported high bits exist here.

`OverDriveTable_t` mixes signed and unsigned 16-bit values; voltage offsets and percentages must be range-checked before transfer.

Multiple table IDs are runtime writable. Sending an overdrive, watermarks, or activity monitor table with the wrong ID can corrupt a different firmware table because the transfer payload is untyped at the mailbox layer.

## Test and Build Signals

Build validation should catch missing type declarations and layout users that reference removed fields, but ABI validation requires offset/size comparison with firmware.

Runtime signals include successful driver-interface version negotiation, PP table upload, metrics table readback, watermarks transfer during display changes, feature-mask enable/disable, OverDrive table transfer, and DPM frequency query/set messages.

Focused validation should exercise AC/DC limits, multiple workloads, GFXOFF/ACG feature toggles, fan table behavior, metrics temperature/throttler reporting, and overdrive edits at boundary values.
