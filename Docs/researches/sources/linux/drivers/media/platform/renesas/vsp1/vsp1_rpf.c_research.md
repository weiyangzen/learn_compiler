# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_rpf.c

## Purpose
`vsp1_rpf.c` implements the Read Pixel Formatter entity. It programs input memory stride/address, input pixel format, color conversion, alpha behavior, crop/partition offsets, interlaced auto-field commands, and RPF entity creation.

## Important APIs/Data Structures
The public factory is `vsp1_rpf_create()`. Internal entity callbacks are `rpf_configure_stream()`, `rpf_configure_frame()`, `rpf_configure_partition()`, and `rpf_partition()`. `struct vsp1_extcmd_auto_fld_body` describes pre-extended display-list data for interlaced top/bottom field addresses. The entity uses `struct vsp1_rwpf` for format, `fmtinfo`, alpha, memory addresses, BRx input index, and cached alpha multiplier.

## Control Flow
Stream configuration writes RPF stride, `INFMT`, byte swap, optional Gen4 extended input format registers, output location, alpha selection, and mask/color-key disable. CSC mode is selected when sink and source bus codes differ. Frame configuration writes fixed alpha and multiplier values, then propagates alpha to UDS. Partition configuration derives the active crop from the precomputed partition, adjusts interlaced height/top, offsets DMA addresses per plane, swaps U/V addresses for Gen3+ three-plane formats when needed, and either writes source addresses directly or fills auto-field command data. The partition callback maps the downstream window back to the RPF crop.

## Dependencies
The file depends on RWPF shared subdev operations, pipeline partition data, display-list body/pre-command helpers, VSP1 format metadata, and VI6 RPF register definitions.

## Integration Points
`vsp1_video.c` calls RPF entity operations while building display lists. `vsp1_vspx.c` reuses RPF0 for ISP ConfigDMA/RAW transfer. BRU/BRS composition placement reaches RPF through `brx_input`. UDS alpha handling depends on `vsp1_pipeline_propagate_alpha()`.

## Risks
Plane offset and subsampling math can corrupt DMA reads, especially with crop, interlace, partitioning, and U/V-swapped 3-plane formats. Gen4 extended format programming must match FourCC interpretation. The interlaced pre-command path assumes a valid pre-command object.

## Test/Build Signals
Compile with VSP1 enabled catches entity callback signatures. Runtime signals include correct crop output, alpha behavior, RGB/YUV CSC, multi-plane YUV with swapped UV, interlaced input, Gen4 10/12-bit formats, and no warnings from missing auto-field commands.
