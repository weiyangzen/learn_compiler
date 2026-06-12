# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_iif.c

## Purpose
This file implements the VSPX IIF ISP Interface entity. It provides an internal three-pad media entity for image/config input into VSPX-style pipelines and writes the IIF control register during stream configuration.

## Important APIs/data structures
- `struct vsp1_iif` embeds the common entity.
- `iif_codes[]` accepts grayscale/raw media-bus formats plus `MEDIA_BUS_FMT_METADATA_FIXED`.
- `iif_pad_ops` reuse generic VSP1 no-conversion pad helpers.
- `iif_configure_stream()` writes `VI6_IIF_CTRL_CTRL` to `VI6_IIF_CTRL`.
- `vsp1_iif_create()` initializes a three-pad internal entity with IIF dimensions.

## Control flow
When the hardware feature is present, the driver creates IIF. Generic pad helpers enumerate and clamp formats. During pipeline configuration, the stream operation appends the IIF control write to the display list.

## Dependencies
It depends on VSP1 core, display-list, IIF header, entity helpers, media-bus format constants, and IIF register macros.

## Integration points
`vsp1_drv.c` creates IIF for VSPX Gen4-style devices. `vsp1_entity_route_setup()` has special route handling for IIF sharing the BRU route with an IIF select bit. VSPX pipeline code uses the IIF as an internal ISP-facing entity.

## Risks
The IIF is not exposed to userspace, but it still needs a media entity function to avoid core warnings. Generic helpers may not fully express separate image and metadata/config pad semantics because they treat non-converting entities uniformly.

## Test/build signals
Build signals include IIF register and entity helper references resolving. Runtime signals include IIF creation on VSPX hardware, successful three-pad entity setup, and IIF route/control register writes in VSPX display lists.
