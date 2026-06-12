# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_quirks.c

## Purpose
This file applies platform-specific AMD DM quirks based on DMI system matches. It currently handles AUX HPD disconnect behavior and eDP0-on-DP1 support for listed Dell and HP systems.

## Important APIs/Data Structures
The main API is `retrieve_dmi_info`. Local data includes `struct amdgpu_dm_quirks`, global `quirk_entries`, callback functions for each quirk, and the `dmi_quirk_table` of `DMI_MATCH` entries.

## Control Flow
`retrieve_dmi_info` clears quirk flags in `amdgpu_display_manager`, runs `dmi_check_system`, and if a table entry callback set a global quirk flag, copies that quirk into `dm->aux_hpd_discon_quirk` or `dm->edp0_on_dp1_quirk` and logs it. Callback execution is driven by Linux DMI matching.

## Dependencies
The file depends on Linux DMI APIs, `amdgpu.h`, `amdgpu_dm.h`, and DRM logging through the display manager's DRM device.

## Integration Points
`aux_hpd_discon_quirk` is consumed by MST AUX handling to tolerate a specific HPD-disconnect AUX error during sideband transactions. `edp0_on_dp1_quirk` is consumed by display/link enumeration logic outside this file.

## Risks
`quirk_entries` is global and sticky after a match; repeated calls for different devices in the same kernel lifetime rely on process-level DMI being a single machine identity. Fixed DMI strings are brittle across OEM naming changes. Adding broad matches could alter AUX error handling or panel mapping on unrelated systems.

## Test/Build Signals
Build signals are simple DMI and AMD DM type compatibility. Runtime signals are boot logs saying the quirk was attached and observed behavior on the listed Dell Precision/OptiPlex and HP Elite/ProBook systems.
