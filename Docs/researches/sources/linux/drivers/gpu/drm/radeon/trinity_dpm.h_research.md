# Research: sources/linux/drivers/gpu/drm/radeon/trinity_dpm.h

## Purpose
`trinity_dpm.h` defines the private data model and SMC helper API used by Trinity Radeon DPM code. It connects the large DPM implementation in `trinity_dpm.c` with message helpers in `trinity_smc.c`.

## Important APIs/Data Structures
- `struct trinity_pl` describes one hardware power level: SCLK, VDDC index, deep/shallow sleep dividers, GNB slow flag, forced NB P-state, display watermark, and VCE watermark.
- `struct trinity_ps` wraps a Radeon power state with multiple `trinity_pl` levels plus NB P-state policy flags, BAPM flags, NB P-state bounds, and UVD clock dividers.
- `struct trinity_sys_info` stores BIOS-derived system data: boot SCLK/UMA clocks, minimum SCLK, dentist VCO, NB DPM enable, NB MCLK/NCLK/voltage tables, thermal limits, voltage mappings, UMA channels, and UVD clock entries.
- `struct trinity_power_info` is the per-device DPM private state: thresholds, policy booleans, boot level, current/requested Radeon and Trinity power states, and system info.
- Declared SMC APIs include BAPM enable, DPM config/force/no-force, UVD DPM config, DCE voltage adjustment, dynamic MGPG config, and SMC mutex acquire/release.

## Control Flow
- `trinity_dpm.c` fills `struct trinity_power_info` during init, then repeatedly updates `current_ps` and `requested_ps` during power-state changes.
- SMC-facing control flow is abstracted as function declarations here and implemented in `trinity_smc.c`; callers use these instead of directly forming PPSMC messages.

## Dependencies
- Includes `sumo_dpm.h` for shared APU power-management constants and mapping table definitions.
- Depends on `SMU_SCLK_DPM_STATE_1_CNTL_0` and `SMU_SCLK_DPM_STATE_0_CNTL_0` from `trinityd.h` being visible before `TRINITY_SIZEOF_DPM_STATE_TABLE` is used by C files.
- Uses Radeon core types such as `struct radeon_device` and `struct radeon_ps`.

## Integration Points
- It is the contract between Trinity DPM policy code and the SMC message layer.
- The structures are stored under Radeon device DPM private state and are interpreted by ASIC DPM hooks.
- UVD and VCE integration is represented by clock divider fields and per-level VCE watermarks.

## Risks
- Structure fields mirror hardware/firmware expectations; changing layout or units without updating all users would silently corrupt DPM programming.
- Flag names overlap by bit value in different domains (`nbps_flags` and `bapm_flags`), so call sites must use them against the correct field.
- Clock and voltage index fields are compact integer encodings, not raw voltages or Hz in every case.

## Test/Build Signals
- This header is validated by building `trinity_dpm.c` and `trinity_smc.c`.
- Runtime validation is indirect: successful power-state parsing and SMC DPM transitions demonstrate that the structure contract still matches the implementation.
