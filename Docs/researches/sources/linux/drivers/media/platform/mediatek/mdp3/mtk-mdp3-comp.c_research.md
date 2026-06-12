# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.c

## Purpose
Implements MDP3 component discovery, clock/power control, component-context binding, and per-block CMDQ register programming operations for RDMA, RSZ, WROT, WDMA, TDSHP, COLOR, CCORR, AAL, HDR, FG, OVL, and PAD.

## Important APIs/Data Structures
Exports `mdp_comp_clock_on()`, `mdp_comp_clock_off()`, `mdp_comp_clocks_on()`, `mdp_comp_clocks_off()`, `mdp_comp_destroy()`, `mdp_comp_config()`, and `mdp_comp_ctx_config()`. Key data include `mdp_comp_ops[]`, OF match tables, global alias counters, `struct mdp_comp`, `struct mdp_comp_ctx`, platform `mdp_comp_data`, GCE event arrays, and register constants from the `mdp_reg_*.h` headers.

## Control Flow
Probe-time `mdp_comp_config()` scans sibling DT nodes, matches component type, maps alias order to public IDs, creates components, maps registers, obtains clocks, resolves CMDQ subsys IDs, records SOF/EOF events, enables runtime PM for DMA-capable blocks, and creates configured sub-components. CMDQ-time component ops initialize/reset blocks, configure frame-level registers, configure sub-frame registers, wait EOF events for DMA blocks, and advance per-sub-frame workarounds. Clock helpers enable PM and clocks for each component plus optional blend-aid components and undo them on completion. `mdp_comp_ctx_config()` maps firmware component parameters to initialized AP components and binds input/output frame pointers.

## Dependencies
Depends on clocks, OF/platform lookup, runtime PM, CMDQ client register lookup, MediaTek MMSYS helpers, platform config helpers, SCP shared-memory structs, and all local MDP3 register headers.

## Integration Points
Called by MDP3 core during probe and by `mtk-mdp3-cmdq.c` while constructing command packets. It consumes `mdp_cfg_data.c` component metadata and SCP-generated `img_compparam` fields.

## Risks
The file is dense with hardware-specific masks and platform branches. Global `p_id` and alias counters mean component setup is not reentrant across different platforms in the same module instance. DMA-capable components require balanced runtime PM. Missing EOF events on DMA blocks fail init. Register writes trust firmware-generated packed config values, so shared-memory ABI mismatches can hang CMDQ or corrupt buffers.

## Test/Build Signals
Signals include component probe across MT8183/MT8188/MT8195 DTs, runtime PM balance, CMDQ packet success for every supported block type, RDMA/WROT/WDMA EOF waits, scaling/rotation/HDR/AAL/FG/OVL/PAD paths, and error handling for missing clocks/events/register resources.
