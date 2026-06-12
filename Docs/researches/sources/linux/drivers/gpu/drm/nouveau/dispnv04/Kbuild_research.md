# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/Kbuild

## Purpose

This Kbuild fragment lists the pre-NV50/NV04 display backend objects that are linked into the main Nouveau driver. It also includes the nested I2C encoder Kbuild fragment.

## Important APIs/Data Structures

- `nouveau-y += dispnv04/*.o` appends core NV04 display objects: arbitration, CRTC, cursor, DAC, DFP, display lifecycle, I2C encoder glue, overlay, and TV support.
- `include $(src)/dispnv04/i2c/Kbuild` adds external encoder module definitions for CH7006 and SIL164.

## Control Flow

When the top-level Nouveau Kbuild includes this file, each listed object is appended to the `nouveau-y` aggregate. The nested I2C Kbuild is then evaluated to define optional standalone encoder modules.

## Dependencies

This file depends on the top-level Kbuild defining `nouveau-y` and on all listed source files existing under `dispnv04`. It also depends on Kconfig symbols consumed by the nested I2C fragment.

## Integration Points

This is the build integration point for `arb.c`, `crtc.c`, `cursor.c`, `dac.c`, `dfp.c`, `disp.c`, `hw.c`, and other NV04 display files. It connects the legacy display path to the main Nouveau driver alongside the NV50 display backend.

## Risks

Removing or renaming an object here can break legacy NVIDIA display support without touching source code. Because all listed objects are unconditional within Nouveau, compile errors in any one NV04 display file break the whole driver build.

## Test/Build Signals

The primary signal is a successful Nouveau build with this fragment included. Link success confirms that inter-file symbols such as `nv04_crtc_create()`, `nv04_dac_create()`, `nv04_dfp_create()`, `nouveau_calc_arb()`, and `nouveau_hw_load_state()` are present.
