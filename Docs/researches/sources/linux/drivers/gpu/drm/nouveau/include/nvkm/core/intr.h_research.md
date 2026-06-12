# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/intr.h

## Purpose
Declares the NVKM interrupt controller core, interrupt priorities/types, handler registration, arm/unarm/rearm helpers, and dispatch entry points.

## Important APIs/Data Structures
- Structs: `nvkm_device`, `nvkm_subdev`, `nvkm_intr`, `nvkm_intr_func`, `nvkm_intr_data`, `list_head`, `nvkm_inth`.
- Enums: `nvkm_intr_prio`, `nvkm_intr_type`, `nvkm_subdev_type`.
- Functions/prototypes: `bool`, `void`, `nvkm_intr_ctor`, `nvkm_intr_dtor`, `nvkm_intr_install`, `nvkm_intr_unarm`, `nvkm_intr_rearm`, `nvkm_intr_block`, `nvkm_intr_allow`, `nvkm_inth_allow`, `nvkm_inth_block`.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/os.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_device`, `nvkm_subdev`, `nvkm_intr`, `nvkm_intr_func`, `nvkm_intr_data`, `list_head`, `nvkm_inth`; functions `bool`, `void`, `nvkm_intr_ctor`, `nvkm_intr_dtor`, `nvkm_intr_install`, `nvkm_intr_unarm`, `nvkm_intr_rearm`, `nvkm_intr_block`, `nvkm_intr_allow`, `nvkm_inth_allow` and 1 more.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
