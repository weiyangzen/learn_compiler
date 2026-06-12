# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.c

## Purpose
Implements GK20A CVB voltage calculation, regulator programming, VID helpers, and constructor setup.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `gk20a_volt_get_cvb_voltage`, `gk20a_volt_get_cvb_t_voltage`, `gk20a_volt_calc_voltage`, `gk20a_volt_vid_get`, `gk20a_volt_vid_set`, `gk20a_volt_set_id`, `gk20a_volt_ctor`, `gk20a_volt_new`.
- Static tables/objects visible in this file: `gk20a_cvb_coef`, `gk20a_volt`.
- Struct types referenced: `gk20a_volt`, `cvb_coef`, `nvkm_volt`, `nvkm_subdev`, `nvkm_volt_func`, `nvkm_device`, `nvkm_device_tegra`.

## Control Flow
- Constructors and helpers such as `gk20a_volt_get_cvb_voltage`, `gk20a_volt_get_cvb_t_voltage`, `gk20a_volt_calc_voltage`, `gk20a_volt_vid_get`, `gk20a_volt_vid_set`, `gk20a_volt_set_id`, `gk20a_volt_ctor`, `gk20a_volt_new` feed a `nvkm_volt_func` table into the common voltage subsystem.
- Runtime voltage changes are backend-specific: GPIO VID, PWM duty, regulator APIs, speedo/CVB calculations, or static tables depending on the file.

## Dependencies
- Includes visible in this file: `priv.h`, `core/tegra.h`, `gk20a.h`.
- Depends on Nouveau voltage, BIOS voltage-map/VID data, GPIO/PWM/regulator helpers, and register accessors according to the backend.

## Integration Points
- Integrates with Nouveau power management by translating requested voltage levels into hardware-specific VID, PWM, GPIO, or regulator operations.
- BIOS-derived tables and chip-specific constructors decide the valid voltage range and backend behavior.

## Risks
- Voltage code directly affects hardware stability; wrong VID mapping, CVB calculation, or regulator/PWM programming can undervolt or overvolt the GPU.
- BIOS table formats and chip-specific coefficient tables make fallback behavior and range checks important.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for volt operations without timeout, fault, or warning logs.
