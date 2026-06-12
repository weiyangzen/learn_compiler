# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/Kbuild

## Purpose
Declares every BIOS parser, image-shadowing backend, and table helper object that is linked into `nvkm-y` for the nouveau kernel driver.

## Important APIs/Data Structures
- Objects/functions: `nvkm/subdev/bios/base.o`, `nvkm/subdev/bios/bit.o`, `nvkm/subdev/bios/boost.o`, `nvkm/subdev/bios/conn.o`, `nvkm/subdev/bios/cstep.o`, `nvkm/subdev/bios/dcb.o`, `nvkm/subdev/bios/disp.o`, `nvkm/subdev/bios/dp.o`, `nvkm/subdev/bios/extdev.o`, `nvkm/subdev/bios/fan.o`, `nvkm/subdev/bios/gpio.o`, `nvkm/subdev/bios/i2c.o`, `nvkm/subdev/bios/iccsense.o`, `nvkm/subdev/bios/image.o`, `nvkm/subdev/bios/init.o`, `nvkm/subdev/bios/mxm.o`.
- Data structure: `nvkm-y` is the aggregate object list for the nouveau NVKM built-in object.

## Control Flow
Kbuild evaluates this file while descending through the NVKM build. Each `nvkm-y += nvkm/subdev/bios/*.o` line adds one BIOS translation unit, including base accessors, BIT/DCB parsers, shadow sources, init-table execution, and newer named table parsers such as `M0203.o` and `P0260.o`.

## Dependencies
Depends on the parent nouveau Kbuild using `nvkm-y` as the aggregate object list. The listed C files depend on the public `subdev/bios/*.h` table contracts and the private shadow interface in `priv.h`.

## Integration Points
This is the build integration point for the BIOS subdev. Omitting an object here removes exported parser functions from the NVKM link even if headers declare them.

## Risks
Object-list drift is the main risk: adding a parser without a matching `nvkm-y` entry causes link failures or unavailable functionality, while stale entries break builds when files are moved or removed.

## Test/Build Signals
The signal is kernel build success for nouveau. There is no runtime path in this file, but `make`/Kbuild will catch missing source files and unresolved symbols introduced by the listed BIOS objects.
