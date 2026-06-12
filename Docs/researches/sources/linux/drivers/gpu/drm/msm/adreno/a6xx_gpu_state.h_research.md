# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.h

## Purpose

This header is the static capture schema for A6xx/A7xx GPU crash dumps. It enumerates register ranges, shader/state blocks, clusters, DBGAHB apertures, indexed CP banks, debugbus blocks, Gen7 selector metadata, and display-name tables consumed by `a6xx_gpu_state.c`.

## Important APIs/Data Structures

- A6xx cluster tables: `a6xx_clusters`, `a6xx_dbgahb_clusters`, `a6xx_hlsq_reglist`, `a6xx_shader_blocks`, `a6xx_reglist`, AHB/VBIF/GBIF register lists, GMU register lists, GPUCC lists, indexed register lists, and debugbus block lists.
- Constants `A6XX_NUM_CONTEXTS` and `A6XX_NUM_SHADER_BANKS` define repeated capture dimensions for older generation context/shader-bank dumps.
- `struct a6xx_cluster`, `struct a6xx_dbgahb_cluster`, `struct a6xx_registers`, `struct a6xx_shader_block`, `struct a6xx_indexed_registers`, and `struct a6xx_debugbus_block` describe static A6xx capture regions.
- Gen7 metadata structures `gen7_sel_reg`, `gen7_cluster_registers`, `gen7_sptp_cluster_registers`, `gen7_shader_block`, and `gen7_reg_list` describe A7xx/A8xx-style snapshot tables imported from generated headers.
- `a7xx_debugbus_blocks`, `a7xx_statetype_names`, `a7xx_pipe_names`, and `a7xx_cluster_names` map Gen7 IDs to printable labels.
- Forward declarations `a6xx_get_cp_roq_size()` and `a7xx_get_cp_roq_size()` are used as runtime count callbacks for indexed register capture.

## Control Flow

- The header has no runtime control flow, but its arrays drive capture loops in `a6xx_gpu_state.c`.
- Register arrays are encoded as inclusive start/end pairs; capture code walks pairs and expands them into individual register reads.
- A6xx shader blocks are captured by selecting an HLSQ state type and iterating shader banks; Gen7 shader blocks add pipe, location, SPTP, and USPTP dimensions.
- Cluster tables drive CP aperture or DBGAHB aperture selection before block reads.
- Debugbus block lists define which GX, GBIF/VBIF, CX, and generation-specific blocks are sampled when optional debugbus capture is enabled.

## Dependencies

- `a6xx.xml.h` provides register constants and enum values used in table definitions.
- Gen7 enum identifiers referenced here are provided by the A7xx XML headers included through `a6xx_gpu.h` before use in the implementation.
- `a6xx_gpu_state.c` supplies the runtime functions declared by callback pointers and includes generated Gen7 snapshot headers for family-specific table instances.

## Integration Points

- `a6xx_gpu_state.c` treats this header as the authoritative list of what to dump and how to print the resulting data.
- Generated snapshot headers supplement the generic Gen7 structures for ADRENO_7XX_GEN1, GEN2, and GEN3 families.
- `a6xx_gmu.c` and `a6xx_gpu.c` influence which tables are safe to read by controlling GX/GMU power state, SPTPRAC state, and GBIF/VBIF generation selection.
- Debug tooling consuming `a6xx_show()` output relies on names and table groupings defined here.

## Risks

- Register ranges are raw numeric pairs. A wrong start/end pair can read invalid hardware addresses, skip critical state, or overrun crashdumper data capacity.
- Table entries are generation-sensitive; A660-only, A650-family, A7xx, and A8xx differences must be reflected in both tables and selection logic.
- Gen7 printable-name arrays are indexed by enum values; missing or reordered enum mappings can print misleading labels.
- Debugbus capture counts assume hardware block widths. Incorrect counts produce malformed ASCII85 data and can make post-processing tools misparse dumps.
- Because this is a header with large static data, adding tables here increases every translation unit that includes it unless inclusion remains limited.

## Test/Build Signals

- Build signal: all register constants, enum values, and callback declarations must resolve when `a6xx_gpu_state.c` includes this header.
- Static validation signal: new register tables should preserve inclusive pair formatting and terminate Gen7 generated arrays with the sentinel convention expected by capture code.
- Runtime signal: crash dumps should show named register groups, shader block types, cluster names, pipe names, and debugbus block names that correspond to the active GPU family.
- Capacity signal: crashdumper-backed sections should avoid `WARN_ON()` from data larger than `A6XX_CD_DATA_SIZE`.
