# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/cursor_reg_cache.h

## Purpose
`cursor_reg_cache.h` defines cached representations of HUBP and DPP cursor register programming. The cache allows cursor position and attribute state to be tracked in software and reused for update/offload paths.

## Important APIs/data structures
`union reg_cursor_control_cfg` mirrors HUBP cursor control bits such as enable, 2x magnify, mode, pitch, and lines per chunk. `struct cursor_position_cache_hubp` caches HUBP control, position, hot spot, and destination X offset registers. `struct cursor_attribute_cache_hubp` caches cursor surface address, control, size, and settings.

`struct cursor_rect` stores a simple cursor rectangle. `union reg_cur0_control_cfg` mirrors DPP cursor control bits, including enable, expansion mode, ROM enable, and mode. `struct cursor_position_cache_dpp` caches DPP cursor control. `struct cursor_attribute_cache_dpp` caches DPP cursor control and FP scale/bias registers. `struct cursor_attributes_cfg` groups HUBP and DPP attribute caches.

## Control flow
Cursor programming code updates these cache structures when applying cursor attributes or positions. Offload and fast-update paths can compare or replay cached register values without reconstructing every field from higher-level cursor objects.

## Dependencies
The header has no explicit includes and assumes fixed-width integer types are available to the including unit.

## Integration points
`struct hubp` embeds HUBP position/attribute caches and a cursor rectangle. `struct dpp` embeds DPP position/attribute caches. HWSS cursor callbacks coordinate these cached values across HUBP and DPP programming.

## Risks
The bitfield layout must match hardware register definitions and compiler assumptions used by the driver. Reserved fields must remain zeroed appropriately. Cache coherency is important: if hardware is programmed without updating the cache, later cursor offload or restore paths can replay stale state.

## Test/build signals
Build signals are successful inclusion from HUBP and DPP headers. Runtime signals include correct cursor enable/disable, movement, hotspot behavior, magnification, pitch/size handling, SDR white level/color scale programming, and cursor offload update correctness.
