# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/i2c.h

## Purpose
This NVKM subdevice header declares the public interface for I2C buses, AUX channels, probing, and DisplayPort AUX transfers. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_i2c_bus_probe`, `i2c_board_info`, `nvkm_i2c_bus`, `nvkm_i2c_bus_func`, `nvkm_i2c_pad`, `mutex`, `list_head`, `i2c_adapter`, `nvkm_i2c_aux`, `nvkm_i2c_aux_func`, `nvkm_i2c`, `nvkm_i2c_func`, `nvkm_subdev`, `nvkm_event`, `nvkm_device`, `i2c_msg`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_i2c_bus_acquire`, `nvkm_i2c_bus_release`, `nvkm_i2c_bus_probe`, `nvkm_i2c_aux_monitor`, `nvkm_i2c_aux_acquire`, `nvkm_i2c_aux_release`, `nvkm_i2c_aux_xfer`, `nvkm_i2c_aux_lnk_ctl`, `nv04_i2c_new`, `nv4e_i2c_new`, `nv50_i2c_new`, `g94_i2c_new`, `gf117_i2c_new`, `gf119_i2c_new`, `gk104_i2c_new`, `gk110_i2c_new`, `gm200_i2c_new`, `nvkm_rdi2cr`, `nv_rd16i2cr`, `nvkm_wri2cr`, `nv_wr16i2cr`, `nvkm_probe_i2c`, `nvkm_rdaux`, `nvkm_wraux`.
- Macros/constants: `__NVKM_I2C_H__`, `NVKM_I2C_BUS_CCB`, `NVKM_I2C_BUS_EXT`, `NVKM_I2C_BUS_PRI`, `NVKM_I2C_BUS_SEC`, `NVKM_I2C_AUX_CCB`, `NVKM_I2C_AUX_EXT`, `NVKM_I2C_PLUG`, `NVKM_I2C_UNPLUG`, `NVKM_I2C_IRQ`, `NVKM_I2C_DONE`, `NVKM_I2C_ANY`.

## Control Flow
This header defines subdevice lifecycle and helper operations for I2C buses, AUX channels, probing, and DisplayPort AUX transfers. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/event.h>`, `<subdev/bios.h>`, `<subdev/bios/i2c.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need I2C buses, AUX channels, probing, and DisplayPort AUX transfers. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when I2C buses, AUX channels, probing, and DisplayPort AUX transfers may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_i2c_new`, `nv4e_i2c_new`, `nv50_i2c_new`, `g94_i2c_new`, `gf117_i2c_new`, `gf119_i2c_new`, `gk104_i2c_new`, `gk110_i2c_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
