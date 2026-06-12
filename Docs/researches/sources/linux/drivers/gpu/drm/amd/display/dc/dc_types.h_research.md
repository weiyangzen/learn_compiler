# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_types.h

## Purpose

`dc_types.h` defines many public display-core data contracts that are not purely hardware-register oriented: EDID and audio capabilities, power state, connection state, scaling and color controls, PSR/Replay configuration, context identity, DSC decoder caps, link and endpoint metadata, panel configuration, DPIA bandwidth allocation, commit parameters, and color-management LUT descriptors.

## Important APIs/Data Structures

- EDID and sink capability types include `dc_edid`, `dc_edid_caps`, `dc_panel_patch`, `dc_mode_info`, and connector/status enums.
- Audio types include CEA audio modes, speaker flags, sample rates, format codes, `audio_mode`, `audio_info`, and `audio_check`.
- Control and context structures include `dc_context`, `hw_asic_id`, power-state enums, clock config, connection type, and EDID read policy.
- PSR and Replay state is represented by `psr_config`, `psr_context`, `psr_settings`, `replay_config`, and `replay_settings`.
- DSC decoder and link metadata include `dsc_dec_dpcd_caps`, `hblank_expansion_dpcd_caps`, `dc_link_status`, HDCP caps, MST allocation tables, and DPIA bandwidth allocation.
- Panel and color-management sections include `dc_panel_config`, MCCS caps, CM2 GPU memory/LUT parameters, and commit/backlight/validation parameter structures.

## Control Flow

This header does not execute logic. It defines the objects that flow from detection and display-manager policy into validation, resource assignment, firmware communication, link programming, color management, panel power control, and commit execution.

## Dependencies

It includes `dc_hw_types.h`, `dc_dp_types.h`, `dc_ddc_types.h`, `dc_versions.h`, `signal_types.h`, `dm_pp_smu.h`, `dm_cp_psp.h`, `dc_panel_config_types.h`, `fixed31_32.h`, `irq_types.h`, and other DC infrastructure through those includes.

## Integration Points

This is a central public header for display core. It links KMS/display-manager integration with sink detection, EDID parsing, audio programming, link policy, panel self-refresh, replay, HDCP, MST, backlight, validation mode, and color-management memory upload paths.

## Risks

- The header is broad and tightly coupled; changes can trigger large rebuilds and subtle behavior shifts.
- Many nested structs contain policy flags whose defaults matter; partial initialization can change feature enablement.
- Several enums and structures mirror firmware, BIOS, DPCD, or userspace-facing concepts, so incompatible changes can break integration.
- Output units vary by field, including Hz/kHz, nits, percentages, fixed-point values, frame counts, bytes, and register-sized fields.

## Test/Build Signals

Build coverage is extensive because most DC public APIs include this header. Behavioral signals include EDID/audio parsing, link detection, PSR/Replay transitions, MST allocation, HDCP capability detection, panel config application, backlight updates, validation mode selection, and CM2 LUT upload paths.
