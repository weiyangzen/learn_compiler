# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_cfg_data.c

## Purpose
Provides SoC-specific static configuration data for MDP3 platforms, including component ID maps, infrastructure OF matches, mutex module maps, component metadata, supported formats, image limits, pipe information, and exported driver-data records.

## Important APIs/Data Structures
Exports `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, `mt8195_mdp_driver_data`, `mdp_cfg_get_id_inner()`, `mdp_cfg_get_id_public()`, and `mdp_cfg_comp_is_dummy()`. Major tables include SoC-local component enums, `*_mdp_probe_infra`, `*_plat_cfg`, `*_mutex_idx`, `*_mdp_comp_data`, `*_formats`, `*_mdp_def_limit`, and `*_pipe_info`.

## Control Flow
There is little dynamic flow. Probe-time code consumes `mtk_mdp_driver_data` selected by compatible match. Component creation maps public `enum mtk_mdp_comp_id` IDs to firmware/SCP inner IDs and device-tree alias order. CMDQ and component code use mutex and pipe tables to choose mutex modules and command-queue paths. Format negotiation uses the format arrays and default limits.

## Dependencies
Depends on `mtk-img-ipi.h`, `mtk-mdp3-cfg.h`, `mtk-mdp3-core.h`, `mtk-mdp3-comp.h`, and `mtk-mdp3-regs.h` for shared MDP3 types, color constants, component IDs, mutex IDs, and platform-data structures.

## Integration Points
Central input for MDP3 core probe, component initialization, M2M format enumeration, CMDQ path construction, and SCP-generated config interpretation. MT8188 reuses the MT8195 platform config, format list, limits, and sub-component DT table while using its own component and pipe maps.

## Risks
These tables are high-risk hardware contracts. A wrong inner ID, alias order, mutex index, register offset index, format depth, or limit can produce silent misrouting or malformed command queues. `mdp_cfg_get_id_public()` treats `inner_id == 0` as invalid, so components using zero as a real firmware ID would not resolve.

## Test/Build Signals
Builds validate table references. Runtime signals include successful SoC probe, correct component discovery, format enumeration, CMDQ mutex routing, and processing on MT8183/MT8188/MT8195 device trees.
