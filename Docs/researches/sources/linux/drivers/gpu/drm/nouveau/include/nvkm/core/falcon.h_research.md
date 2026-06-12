# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/falcon.h

## Purpose
Declares the NVKM Falcon microcontroller abstraction, memory transfer helpers, generation-specific Falcon operations, and Falcon firmware load/sign/boot state.

## Important APIs/Data Structures
- Structs: `nvkm_falcon_func_pio`, `nvkm_falcon`, `nvkm_falcon_func_dma`, `nvkm_falcon_func`, `nvkm_subdev`, `nvkm_falcon_fw`, `nvkm_falcon_fw_func`, `nvkm_firmware`, `nvkm_memory`, `nvkm_vmm`, `nvkm_vma`, `nvkm_device` and 5 more.
- Enums: `nvkm_falcon_mem`.
- Functions/prototypes: `nvkm_falcon_dtor`, `nvkm_falcon_reset`, `nvkm_falcon_riscv_active`, `nvkm_falcon_intr_retrigger`, `gm200_flcn_reset_wait_mem_scrubbing`, `gm200_flcn_disable`, `gm200_flcn_enable`, `gm200_flcn_bind_inst`, `gm200_flcn_bind_stat`, `gm200_flcn_tracepc` and 27 more.
- Macro/register families: `FLCN_PRINTK`, `FLCN_DBG`, `FLCN_ERR`, `FLCN_ERRON`, `FLCNFW_PRINTK`, `FLCNFW_DBG`, `FLCNFW_ERR`, `nvfw_falcon_cmd`, `NV_FALCON_CMD`.
- Defines 9 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/firmware.h`, `engine/falcon.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_falcon_func_pio`, `nvkm_falcon`, `nvkm_falcon_func_dma`, `nvkm_falcon_func`, `nvkm_subdev`, `nvkm_falcon_fw`, `nvkm_falcon_fw_func`, `nvkm_firmware`, `nvkm_memory`, `nvkm_vmm` and 7 more; functions `nvkm_falcon_dtor`, `nvkm_falcon_reset`, `nvkm_falcon_riscv_active`, `nvkm_falcon_intr_retrigger`, `gm200_flcn_reset_wait_mem_scrubbing`, `gm200_flcn_disable`, `gm200_flcn_enable`, `gm200_flcn_bind_inst` and 29 more.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
