# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-fw.c

## Purpose
This file implements the FetchWarp display fetch unit, a fetch-unit variant with PEC dynamic routing and FetchWarp-specific format/control registers.

## Important APIs/Data Structures
- `struct dc_fw` wraps `struct dc_fu`.
- FetchWarp register offsets mirror common fetch-unit fractions plus `FRAMEDIMENSIONS` and `CONTROL`.
- `dc_fw_set_fmt()`, `dc_fw_set_framedimensions()`, and `dc_fw_init()` extend common fetch-unit behavior.

## Control Flow
Bind maps PEC and config resources, creates regmaps, resolves instance ID, fills all fraction register offsets, assigns `LINK_ID_FETCHWARP2` and `DC_FETCHUNIT_FW2`, installs ops, and stores the fetch unit in `dc_drm->fu_disp`. Runtime init clears PEC dynamic routing, performs common hardware init, and enables sticky shadow-load requests.

## Dependencies
- Linux component, platform resources, regmap, and DRM fourcc metadata.
- Shared fetch-unit helpers in `dc-fu.c`.
- `dc-drv.h` for aggregate storage and ID lookup.

## Integration Points
- Plane initialization maps one primary plane to this fetch unit by plane index when available.
- Layer blend secondary input can select `LINK_ID_FETCHWARP2`.
- Pixel engine runtime resume initializes the FetchWarp through its ops table.

## Risks
- Instance table recognizes only hardware ID 2 at a fixed base address.
- Format programming relies on common pixel format maps and currently disables YUV conversion.
- PEC dynamic routing starts at `LINK_ID_NONE`; plane code must connect it before display.

## Test/Build Signals
- Bind failures expose missing PEC/config resources or unknown instance ID.
- Plane update paths validate framebuffer constraints before programming FetchWarp.
