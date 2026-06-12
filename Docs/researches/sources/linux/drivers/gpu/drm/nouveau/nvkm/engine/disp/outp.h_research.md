# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.h

## Purpose
- Defines the NVKM display output path object, its protocol-specific state, and the function-table interface used by generic and DP outputs.

## Important APIs/Data Structures
- `struct nvkm_outp` stores function table, owning display, DCB output record, I2C bus, connector pointer, identity flag, acquisition bits, assigned IOR, protocol-specific LVDS/DP state, NVKM object, and assembly head.
- DP state includes VBIOS DP data, AUX object, DPCD bytes, LTTPR data, supported rates, mutex, and desired link-training state.
- `struct nvkm_outp_func` defines lifecycle, detect/EDID, inherit/acquire/release, backlight, AUX, DP train/drive, and MST ID hooks.
- Declares common output construction, destruction, detection, acquisition, release, inheritance, and backlight helpers.

## Control Flow
- No direct flow; `outp.c` and `dp.c` implement the declared behavior while generation files provide IOR callbacks consumed through assigned outputs.

## Dependencies
- Includes `priv.h`, DRM DP definitions, and BIOS DCB/DP structures.
- Refers to `struct nvkm_conn`, `struct nvkm_i2c_bus`, `struct nvkm_i2c_aux`, and `struct nvkm_ior` through included/forward declarations.

## Integration Points
- Output objects are created during display oneinit and stored on `disp->outps`.
- DP-specific members are initialized by `nvkm_dp_new()` and used by common DP training.
- Modeset and backlight paths use the acquisition and function-table hooks declared here.

## Risks
- The union of LVDS and DP state means callers must respect `outp->info.type` before accessing protocol members.
- Acquisition bit flags distinguish private/backlight and user/modeset ownership; misuse can release an IOR still needed by another path.
- DP link-training state is protected by a mutex in `dp.c`; code outside that path must avoid unsynchronized mutations.

## Test/Build Signals
- Compile coverage through output, DP, and generation files validates the interface.
- Runtime signals include output list creation, DP AUX/training, backlight get/set, MST ID assignment, and modeset resource acquisition.
