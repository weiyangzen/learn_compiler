# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/firmware.h

## Purpose
Declares NVKM firmware resource wrappers, firmware loading modes, blob/name/request helpers, and memory-backed firmware access callbacks.

## Important APIs/Data Structures
- Structs: `nvkm_firmware`, `nvkm_firmware_func`, `nvkm_device`, `nvkm_firmware_mem`, `nvkm_memory`, `scatterlist`, `sg_table`, `nvkm_subdev`, `firmware`, `nvkm_blob`.
- Enums: `nvkm_firmware_type`.
- Functions/prototypes: `nvkm_firmware_dtor`, `nvkm_firmware_put`.
- Macro/register families: `nvkm_firmware_load`.
- Defines 1 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/memory.h`, `core/option.h`, `core/subdev.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_firmware`, `nvkm_firmware_func`, `nvkm_device`, `nvkm_firmware_mem`, `nvkm_memory`, `scatterlist`, `sg_table`, `nvkm_subdev`, `firmware`, `nvkm_blob`; functions `nvkm_firmware_dtor`, `nvkm_firmware_put`.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
