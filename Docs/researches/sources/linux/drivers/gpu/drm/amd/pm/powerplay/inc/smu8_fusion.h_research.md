# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu8_fusion.h

## Purpose
This header defines SMU8 fusion/APU clock and monitoring tables. It covers CU power-gating scoreboard state, a port-80 monitor table, display power-management bit fields, and breakdown tables for SCLK, LCLK, ECLK, VCLK, DCLK, and ACLK levels.

## Important APIs/Data Structures
`SMU8_GfxCuPgScoreboard` records whether graphics CU power gating is enabled. `SMU8_Port80MonitorTable` defines MMIO/memory shadowing addresses, buffer size/position, polling interval, and CSR/DRAM shadow enables. `SMU8_Fusion_ClkLevel` is the reusable per-clock level with GNB/GFX VIDs, DFS DID, deep sleep DID, DFS bypass, and frequency. Breakdown tables include `SMU8_Fusion_SclkBreakdownTable`, `SMU8_Fusion_LclkBreakdownTable`, `SMU8_Fusion_EclkBreakdownTable`, `SMU8_Fusion_VclkBreakdownTable`, `SMU8_Fusion_DclkBreakdownTable`, `SMU8_Fusion_AclkBreakdownTable`, and the aggregate `SMU8_Fusion_ClkTable`.

## Control Flow
There is no executable logic. The table model is declarative: each clock domain has fixed slots, DPM-off and optional power-off levels, valid masks, and max indices that firmware or driver code can use to select operating states.

## Dependencies
It includes `smu8.h` and relies on its packing context and common firmware definitions. It defines local maximum counts such as `NUM_SCLK_LEVELS`, `NUM_LCLK_LEVELS`, `NUM_UVD_LEVELS`, `NUM_ECLK_LEVELS`, and `NUM_ACLK_LEVELS`.

## Integration Points
Clock breakdown tables integrate with fusion DPM setup for graphics, link, multimedia, and ACP domains. Display power-management bit masks integrate with policy fields that coordinate CPU C-state/P-state behavior and display timing separation. Port-80 monitoring integrates firmware diagnostics with memory/MMIO shadow buffers.

## Risks
Each clock table has fixed 8-entry arrays; consumers must honor valid masks and max indices. Some power-off levels are commented out for SCLK/LCLK, so code must not assume every domain has both DPM-off and power-off entries. Port-80 memory fields require correct address and buffer sizing to avoid telemetry corruption.

## Test/Build Signals
Build should confirm `smu8.h` is available and packing is balanced. Runtime signals include valid clock masks, correct max indices, expected DPM-off/power-off clock behavior, and port-80 monitor buffers advancing without overruns.
