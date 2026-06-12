# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mc/base.c

## Purpose
Provides common master-control subdevice construction, init dispatch, reset/enable/disable helpers, interrupt registration, and a small `unk260` dispatch hook.

## Important APIs/Data Structures
Important APIs are `nvkm_mc_new_()`, `nvkm_mc_reset()`, `nvkm_mc_disable()`, `nvkm_mc_enable()`, `nvkm_mc_enabled()`, `nvkm_mc_intr_mask()`, and `nvkm_mc_unk260()`. It consumes `struct nvkm_mc_func`, `struct nvkm_mc_map`, and `struct nvkm_mc_device_func` from `priv.h`.

## Control Flow
Constructor allocates `struct nvkm_mc`, initializes the subdev, stores the function table, and optionally registers interrupt leaves with `nvkm_intr_add()`. Reset-mask resolution first asks TOP, then falls back to the backend reset map while honoring `noauto`. Reset disables and reenables the matched PMC mask; enable/disable/read use backend device callbacks.

## Dependencies
Depends on `priv.h`, `core/option.h`, and `subdev/top.h`; it also calls core interrupt helpers and common subdev construction.

## Integration Points
All MC generation files integrate through `nvkm_mc_new_()`. Other subdevices use the exported reset/enable/intr-mask helpers to control their hardware blocks.

## Risks
A missing `device` callback table would make reset/enable paths unsafe. Reset-mask mismatches can reset the wrong engine. Interrupt registration leaf count depends on `intr_nonstall` and must match backend register layout.

## Test/Build Signals
Build signal is all generation constructors linking to `nvkm_mc_new_()`. Runtime signals include successful interrupt registration, TOP/reset-map resolution, and engine reset/enable behavior.
