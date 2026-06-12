# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/volt/base.c

## Purpose
Implements common voltage mapping, VID lookup, BIOS table parsing, one-time initialization, and constructor behavior.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_volt_set`, `nvkm_volt_map_min`, `nvkm_volt_map`, `nvkm_volt_set_id`, `nvkm_volt_parse_bios`, `nvkm_volt_speedo_read`, `nvkm_volt_init`, `nvkm_volt_oneinit`, `nvkm_volt_dtor`, `nvkm_volt_ctor`, `nvkm_volt_new_`.
- Static tables/objects visible in this file: `nvkm_volt`.
- Struct types referenced: `nvkm_volt`, `nvkm_subdev`, `nvkm_bios`, `nvbios_vmap_entry`, `nvbios_volt_entry`, `nvbios_volt`, `nvkm_subdev_func`, `nvkm_volt_func`, `nvkm_device`, `nvbios_vmap`.

## Control Flow
- One-time initialization parses voltage IDs, voltage maps, and BIOS/board data, then exposes lookup helpers for voltage-to-VID and VID-to-voltage conversion.
- Set paths route requested microvolts through the selected backend callbacks, with guardrails for min/max ranges and unsupported table formats.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/bios.h`, `subdev/bios/vmap.h`, `subdev/bios/volt.h`, `subdev/therm.h`.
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
