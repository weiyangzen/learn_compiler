# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-common.c

## Purpose
`vimc-common.c` provides shared VIMC helpers for pixel-format mapping, source-entity detection, video-device link validation, and V4L2 subdevice registration. It centralizes common rules used by sensors, processors, scalers, and capture nodes.

## Important APIs and Data Structures
The file defines `vimc_pix_map_list`, mapping media bus codes to V4L2 pixel formats, bytes per pixel, and Bayer status. Public helpers include `vimc_is_source()`, `vimc_pix_map_by_index()`, `vimc_mbus_code_by_index()`, `vimc_pix_map_by_code()`, `vimc_pix_map_by_pixelformat()`, `vimc_vdev_link_validate()`, and `vimc_ent_sd_register()`.

## Control Flow
Format lookup routines linearly scan `vimc_pix_map_list`. Link validation obtains source and sink formats from either subdev pad state or video-device callbacks, prints the comparison, then enforces width, height, pixelformat, field, colorspace, and non-default colorimetry compatibility. Subdevice registration initializes `v4l2_subdev`, media pads, optional active state, and V4L2 device registration.

## Dependencies
The file uses Linux module/init headers, V4L2 controls, media entities, subdev calls, and declarations from `vimc-common.h`.

## Integration Points
Every VIMC entity type uses this file for format lookup or subdev registration. Capture nodes use `vimc_vdev_link_validate()` as media entity operations, while subdevs use the shared `v4l2_subdev_link_validate` wrapper set by `vimc_ent_sd_register()`.

## Risks
`vimc_get_pix_format()` assumes `vimc_pix_map_by_code()` returns non-null for subdev formats; invalid active state could dereference null. The pixel map list ordering matters because scaler enumeration expects non-Bayer formats first. Link validation returns success early if either colorspace is default, which intentionally relaxes colorimetry checks.

## Test and Build Signals
Build should ensure all VIMC entity files link to these helpers. Runtime tests should enumerate codes, validate Bayer and non-Bayer mappings, exercise compatible and incompatible media links, and register subdevs with and without active-state internal ops.
