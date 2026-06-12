# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.h

## Purpose
This header declares the DP output constructor and helper entry points, and defines the local DPCD register offsets and bit fields used by the DP training implementation.

## Important APIs/Data Structures
- `nvkm_dp_new()` creates a DP-capable `struct nvkm_outp`.
- `nvkm_dp_disable()` executes the DP DisableLT path for an output/resource pair.
- `nvkm_dp_enable()` toggles AUX power/monitoring state.
- The `DPCD_RC*`, `DPCD_LC*`, `DPCD_LS*`, `DPCD_SC*`, and `DPCD_LTTPR*` constants cover receiver capabilities, link configuration, link status, sink power, and LTTPR register spaces.

## Control Flow
The header has no runtime control flow. Its constants are consumed by `dp.c` to read capabilities, select training patterns, configure link bandwidth/lane count, inspect lane status, program voltage/pre-emphasis/post-cursor settings, and walk LTTPR repeaters.

## Dependencies
It includes `outp.h`, which pulls in display output state and DRM DP declarations. The constants mirror DPCD addresses needed by the implementation and avoid scattering magic numbers through `dp.c`.

## Integration Points
DP-aware output function tables expose hooks declared indirectly through `outp.h`; this header supplies the shared constructor and the public helpers used by output initialization and inheritance paths.

## Risks
Incorrect bit masks in this header would silently corrupt training decisions. The LTTPR address macros rely on a 1-based repeater index, matching the reverse traversal used by `dp.c`.

## Test/Build Signals
Compile-time signals are use by `dp.c` and generation DP hooks. Runtime validation is indirect: DPCD capability parsing, TPS selection, LTTPR training, and power-state writes must match sink behavior.
