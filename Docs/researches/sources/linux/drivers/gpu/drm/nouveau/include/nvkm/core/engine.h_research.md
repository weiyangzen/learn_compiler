# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/engine.h

## Purpose
Declares the NVKM engine base object, channel class hooks, engine lifecycle hooks, tile callback, and object/channel creation dispatch points.

## Important APIs/Data Structures
- Structs: `nvkm_engine`, `nvkm_chan`, `nvkm_fb_tile`, `nvkm_subdev_func`, `nvkm_engine_func`, `nvkm_subdev`, `nvkm_oclass`, `nvkm_device_oclass`, `nvkm_object`, `nvkm_object_func`, `nvkm_sclass`, `nvkm_device`.
- Enums: `nvkm_suspend_state`, `nvkm_subdev_type`.
- Functions/prototypes: `bool`, `nvkm_engine_ref`, `nvkm_engine_unref`, `nvkm_engine_reset`, `nvkm_engine_tile`, `nvkm_engine_chsw_load`.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/subdev.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_engine`, `nvkm_chan`, `nvkm_fb_tile`, `nvkm_subdev_func`, `nvkm_engine_func`, `nvkm_subdev`, `nvkm_oclass`, `nvkm_device_oclass`, `nvkm_object`, `nvkm_object_func` and 2 more; functions `bool`, `nvkm_engine_ref`, `nvkm_engine_unref`, `nvkm_engine_reset`, `nvkm_engine_tile`, `nvkm_engine_chsw_load`.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
