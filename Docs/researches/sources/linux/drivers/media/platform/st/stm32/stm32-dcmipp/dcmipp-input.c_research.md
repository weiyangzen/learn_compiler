# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-input.c

## Purpose
This file implements the DCMIPP input bridge subdevice. It negotiates sink/source media-bus formats, configures either the parallel/BT.656 input interface or CSI-2 input selection/filtering, and forwards stream enable/disable to the external upstream source subdevice.

## Important APIs and Data Structures
- Register macros cover parallel interface control/sync registers, input mux control, and CSI pipe data-type filter registers.
- `dcmipp_inp_pix_map_list[]` maps sink codes to source codes, parallel PRCR format/swap settings, and CSI-2 data types for RGB, YUV, GREY, Bayer, and JPEG.
- `struct dcmipp_inp_device` embeds `dcmipp_ent_device`, V4L2 subdevice, device pointer, and MMIO base.
- Format helpers enumerate unique sink/source codes, validate by code, clamp dimensions to DCMIPP limits, reject JPEG on BT.656, and mirror sink format to source.
- Stream helpers configure the selected bus type and delegate streaming to the upstream source.

## Control Flow
Entity init allocates the input device and registers a two-pad video-interface-bridge subdevice. Initial state sets both pads to 640x480 RGB565 defaults. Sink `set_fmt` validates and stores the requested format, then copies it to the source pad and adjusts the source code according to the pixel map. Source `set_fmt` can also be adjusted to a valid mapped code. Format changes are rejected while streaming.

On stream enable, the subdevice finds the remote upstream source linked to its sink pad. For parallel or BT.656 input, it programs sync polarities, embedded sync codes, hardware format, optional byte-cycle swap, selects the parallel interface, and enables it. For CSI-2 input, it programs pipe data-type filtering based on the mapped CSI datatype, allowing all data types for JPEG/unknown datatype cases, and selects CSI input. It then enables upstream streaming. Stream disable stops the upstream source and disables the parallel interface when applicable.

## Dependencies
The file depends on V4L2 subdevice state/streams APIs, media graph helpers, MIPI CSI-2 datatype definitions, V4L2 mediabus code definitions, and common DCMIPP helpers/register wrappers. Its bus configuration is populated by the DCMIPP core during async binding.

## Integration Points
`dcmipp-core.c` creates this entity as `dcmipp_input` and links the external source into its sink pad and byteproc to its source pad. It is the place where endpoint bus parsing from the core becomes concrete hardware programming. It starts the upstream source before downstream capture receives data.

## Risks
The sink/source pixel map contains format conversion/reordering assumptions; incorrect mapping can lead to wrong byte order or CSI data-type filtering. JPEG over CSI uses AllDT filtering, which can pass unexpected packets. BT.656 explicitly excludes JPEG and requires 8-bit bus width from core validation. The register wrappers rely on `inp` having `dev` and `regs` members.

## Test and Build Signals
Build signals are linkage into the DCMIPP module and successful use of `dcmipp_ent_sd_register()`. Runtime signals include media-bus code enumeration on both pads, correct source format propagation, parallel PRCR programming for RGB/YUV/BT.656 endpoints, CSI P0FSCR datatype filtering for CSI endpoints, upstream source stream enable/disable calls, and successful capture through the downstream byteproc/bytecap path.
