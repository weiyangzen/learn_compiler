# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_printk.h

## Purpose
Provides tile-scoped logging and DRM printer helpers that include tile ID in messages.

## Important APIs/Data Structures
Macros include `xe_tile_err()`, `xe_tile_warn()`, `xe_tile_notice()`, `xe_tile_info()`, `xe_tile_dbg()`, WARN variants, and printer constructors `xe_tile_err_printer()`, `xe_tile_info_printer()`, and `xe_tile_dbg_printer()`.

## Control Flow
Call sites pass a tile pointer; macros prepend `Tile%u:` and delegate to device-level logging. DRM printer callbacks route formatted output through tile-aware logging.

## Dependencies
Depends on `xe_printk.h`, `drm_printer`, and tile/device fields.

## Integration Points
Used by tile and tile-adjacent subsystems that need clear multi-tile diagnostics, and by SR-IOV tile logging wrappers.

## Risks
The macros dereference `tile->xe` and `tile->id`; use before tile initialization can crash or mislabel logs.

## Test/Build Signals
Compile format-string users and verify logs on multi-tile devices include the correct tile number.
