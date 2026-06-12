# Research: sources/linux/drivers/dpll/zl3073x/fw.c

## Purpose
This file parses a textual firmware bundle format into typed components and dispatches those components to the correct flash primitive and destination layout for ZL3073x devices.

## Important APIs/Data Structures
Core types are `enum zl3073x_flash_type`, `struct zl3073x_fw_component_info`, `struct zl3073x_fw_component`, and `struct zl3073x_fw`. Exported APIs are `zl3073x_fw_load()`, `zl3073x_fw_free()`, and `zl3073x_fw_flash()`. The static `component_info[]` table maps component names like `utility`, `firmware1`, `firmware2`, and `config0..config6` to maximum size, load address, flash method, and flash pages.

## Control Flow
`zl3073x_fw_load()` repeatedly calls `zl3073x_fw_component_load()` until the input buffer is exhausted or an error occurs. Each component parse reads a `name count` header, validates the component type and size, allocates storage, then parses `count` 32-bit words from text. `zl3073x_fw_flash()` iterates the populated component slots in numeric order and passes each to `zl3073x_fw_component_flash()`, which selects `flash_page`, `flash_sectors`, or page-plus-copy behavior from `component_info[]`.

## Dependencies
This file depends on `flash.h` for actual programming and on `core.h` primarily for device logging context. It also depends on `fw.h` for the public type definitions and on extack for user-facing parse errors.

## Integration Points
`devlink.c` is the primary caller: it loads user-supplied firmware text into a `struct zl3073x_fw`, enters flash mode, flashes the components, and then frees the parsed bundle.

## Risks
The parser is permissive in format but strict in component identity and sizes. Corrupt or duplicate components fail the whole load, which is good for consistency but means users need precise bundle formatting. Component flashing order is determined by enum order, so changing IDs or table ordering would alter update semantics.

## Test/Build Signals
Strong runtime signals include clear extack messages for malformed bundles, duplicate-component detection, and correct flashing behavior for each component type. Compile-time confidence is moderate because the component table is covered by a static assertion against `ZL_FW_NUM_COMPONENTS`.
