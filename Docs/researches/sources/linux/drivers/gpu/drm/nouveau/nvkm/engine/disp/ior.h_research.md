# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.h

## Purpose
- Defines the NVKM output-resource abstraction for DAC, SOR, and PIOR blocks and the function-table contracts for routing, analog sense, HDMI, DP, HDA, and backlight operations.

## Important APIs/Data Structures
- `struct nvkm_ior` stores type/id/name, HDA capability, identity flag, armed/assembly output state, DP armed state, and TMDS high-speed state.
- `struct nvkm_ior_state` records associated output, raster generator divisor, EVO protocol, protocol enum, link, and active head mask.
- `struct nvkm_ior_func` aggregates route/state/power/sense/clock/workaround hooks and nested `bl`, `hdmi`, `dp`, and `hda` operation tables.
- Declares many generation helper constructors and callback symbols used across display files.

## Control Flow
- No direct executable flow; the structures are invoked by output acquisition, DP training, HDMI programming, supervisor phases, and display init paths.

## Dependencies
- Includes `priv.h` and forward-declares `struct nvkm_i2c_aux`.
- Extern declarations rely on implementation files in this directory, including NV50, G94, GT215, GF119, GM200, GV100, and TU102-related helpers.

## Integration Points
- `outp.c` assigns and releases IORs, calls route hooks, and reads `ior->arm`/`ior->asy`.
- `dp.c` uses `ior->func->dp` for link training.
- HDMI/audio/backlight control paths call the nested function tables through `struct nvkm_outp`.

## Risks
- This is the central ABI between generation files; function signature changes have broad fallout.
- State fields are interpreted by both hardware-specific code and common output routing, so stale `arm`/`asy` data can cause bad modesets.
- Lane maps and protocol enums are hardware-specific and not validated by the type system.

## Test/Build Signals
- Build coverage across all listed generation files validates symbol and callback compatibility.
- Runtime signals include route get/set, DP training, HDMI infoframes/SCDC, HDA ELD/HPD, backlight control, and analog sense where supported.
