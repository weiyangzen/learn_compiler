# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/device.h

## Purpose
Declares the core NVKM device object, chip layout hooks, device functions, BAR identifiers, privileged register access macros, and device logging helpers.

## Important APIs/Data Structures
- Structs: `nvkm_device`, `nvkm_device_func`, `nvkm_device_quirk`, `device`, `list_head`, `mutex`, `nvkm_device_chip`, `notifier_block`, `nvkm_subdev`, `nvkm_engine`, `nvkm_device_pci`, `nvkm_device_tegra` and 4 more.
- Enums: `nvkm_subdev_type`, `nvkm_device_type`, `nvkm_bar_id`, `nvkm_suspend_state`.
- Functions/prototypes: `nvkm_device_subdev`, `nvkm_device_engine`, `int`, `void`, `resource_size_t`, `nvkm_device_find`, `nvkm_device_del`.
- Macro/register families: `NVKM_LAYOUT_ONCE`, `NVKM_LAYOUT_INST`, `nvkm_rd08`, `nvkm_rd16`, `nvkm_rd32`, `nvkm_wr08`, `nvkm_wr16`, `nvkm_wr32`, `nvkm_mask`, `NVKM_RD32_`, `NVKM_RD32`, `nvdev_printk_`.
- Defines 22 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/oclass.h`, `core/suspend_state.h`, `core/intr.h`, `core/layout.h`, `core/layout.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_device`, `nvkm_device_func`, `nvkm_device_quirk`, `device`, `list_head`, `mutex`, `nvkm_device_chip`, `notifier_block`, `nvkm_subdev`, `nvkm_engine` and 6 more; functions `nvkm_device_subdev`, `nvkm_device_engine`, `int`, `void`, `resource_size_t`, `nvkm_device_find`, `nvkm_device_del`.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
