# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.h

## Purpose

This header defines the SMU8 hardware-manager private data model. It captures Carrizo/Stoney DPM limits, AtomBIOS-derived system information, display PHY metadata, power-state representation, NB p-state policy flags, CC6 settings, and backend runtime state used by `smu8_hwmgr.c`.

## Important APIs/Data Structures

- Constants define SMU8 table sizes and defaults, including `SMU8_NUM_NBPSTATES`, `SMU8_NUM_NBPMEMORYCLOCK`, `MAX_DISPLAY_CLOCK_LEVEL`, `SMU8_MAX_HARDWARE_POWERLEVELS`, `SMU8_VOTINGRIGHTSCLIENTS_DFLT0`, and `SMU8_MIN_DEEP_SLEEP_SCLK`.
- `struct smu8_dpm_entry` stores soft/hard min and max clocks for a DPM domain.
- `struct smu8_sys_info` stores boot UMA/SCLK, dentist VCO, NB DPM support, NB memory/N clocks, NB voltage indices, display clocks, HTC limits, system config, and UMA channel count.
- Display PHY helpers define PHY id and lane bit packing through `DDI_POWERGATING_ARG` and `struct smu8_display_phy_info`.
- `struct smu8_power_level` and `struct smu8_power_state` describe per-level SCLK, voltage index, dividers, NB/display/VCE watermark data, UVD clocks, action flags, and low-memory p-state disable flags.
- `struct smu8_hwmgr` is the backend object containing policy defaults, current/requested power states, clock thresholds, feature flags, table offsets, DPM entries, boot levels, intervals, power-gated state, CAC logging addresses, and max SCLK cache.

## Control Flow

- The header has no executable flow, but its structures define the state transitions implemented by `smu8_hwmgr.c`.
- `struct smu8_hwmgr` starts with default policy values, is populated from AtomBIOS system information, then carries DPM limits and power-gate booleans through runtime callbacks.
- `enum smu8_pstate_previous_action` records whether low-memory p-state should be forced high, released from forced high, or left unchanged during power-state transitions.
- `struct pp_disable_nb_ps_flags` provides a bitfield and raw integer view for callers that track why NB p-state switching is disabled.

## Dependencies

- The header includes `cgs_common.h` and `ppatomctrl.h` for CGS/AtomBIOS-related types used by backend code.
- Many fields are interpreted by SMC messages and SMU8 firmware tables in `smu8_hwmgr.c`; the header intentionally contains state, not firmware protocol definitions.
- It relies on common kernel integer and boolean types through included headers.

## Integration Points

- `smu8_hwmgr.c` allocates this backend and stores it in `pp_hwmgr::backend`.
- PowerPlay table parsing fills `struct smu8_power_state` levels and UVD clocks.
- Display and media paths influence `smu8_hwmgr` fields for display configuration, power-gating status, and UVD/VCE DPM limits.
- SMC feature flags in `dpm_flags` mirror firmware enablement for SCLK, UVD, VCE, and ACP DPM.

## Risks

- Several fixed-size arrays are indexed from firmware, AtomBIOS, or SMC-reported levels. Any mismatch between reported counts and constants can cause invalid access in implementation code.
- `struct smu8_hwmgr` is large and stateful. Partial initialization can leave policy fields at zero, which may be meaningful rather than obviously invalid.
- Bitfield layout in `struct pp_disable_nb_ps_flags` is compiler-defined C bitfield layout; code also exposes a raw `u32All`, so portability depends on kernel/compiler assumptions.
- Macros such as `DDI_POWERGATING_ARG` pack multiple fields into one 32-bit argument. Bad shift or lane-mask usage would be hard to diagnose at the call site.

## Test/Build Signals

- Build signal: consumers must compile with all structure definitions and constants visible, and `smu8_hwmgr.c` must match these field names exactly.
- Initialization signal: after backend init, `sys_info` should contain nonzero boot clocks and sensible HTC limits.
- Runtime signal: DPM entries should be populated before callbacks set SMC soft/hard clock limits, and power-gated booleans should track UVD/VCE/ACP gate state.
