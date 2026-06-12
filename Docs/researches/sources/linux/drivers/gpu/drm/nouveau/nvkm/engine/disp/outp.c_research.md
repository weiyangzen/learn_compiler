# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.c

## Purpose
- Implements common output path objects and output-resource acquisition/routing for nouveau display outputs.
- Handles output detection, inherited boot-state discovery, backlight get/set mediation, and generic output construction.

## Important APIs/Data Structures
- Exports `nvkm_outp_new_()`, `nvkm_outp_new()`, `nvkm_outp_del()`, `nvkm_outp_init()`, `nvkm_outp_detect()`, `nvkm_outp_inherit()`, `nvkm_outp_acquire()`, `nvkm_outp_release()`, `nvkm_outp_acquire_or()`, `nvkm_outp_acquire_ior()`, `nvkm_outp_release_or()`, `nvkm_outp_bl_get()`, and `nvkm_outp_bl_set()`.
- `nvkm_outp_route()` reconciles assembly (`asy`) and armed (`arm`) output-to-IOR bindings and calls hardware route set hooks.
- `nvkm_outp_xlat()` maps DCB output type/location to IOR type and protocol.

## Control Flow
- Construction stores DCB output metadata, finds an I2C bus when not GSP-managed, logs output details, and rejects output types that cannot map to an IOR/protocol.
- Acquisition first reuses existing assignment, handles identity-mapped panels, prefers currently armed ORs, then selects free HDA/non-HDA-compatible ORs based on requested audio support.
- Release clears the user's acquisition bit and drops `ior->asy.outp` when no users remain, then reroutes hardware.
- Init asks the output function to inherit current hardware routing, reads IOR state, validates protocol/head presence, and records inherited armed output state.
- Detection uses connector HPD GPIO when available and returns DP absence directly on low HPD.

## Dependencies
- Depends on connector, DP, IOR, BIOS DCB, GPIO, I2C, and display private structures.
- Calls generation route/state/backlight functions through `struct nvkm_ior_func` and DP disable through `nvkm_dp_disable()`.

## Integration Points
- `nv50_disp_oneinit()` constructs outputs and later assigns connectors.
- DP outputs override the generic function table in `dp.c` while reusing acquire/release/detect/backlight behavior.
- Modeset code uses acquire/release to assign output resources before programming heads and links.

## Risks
- Resource selection policy affects multi-output modesets, HDA audio availability, and panel identity constraints.
- Inherited route detection must match hardware route registers; wrong route get hooks can leave active firmware displays unmanaged.
- HPD-only detection returns unknown for non-DP low-HPD outputs to preserve older behavior, which can trigger slower DDC probing.

## Test/Build Signals
- Build verifies DCB/GPIO/I2C and IOR function-table compatibility.
- Runtime signals include output construction logs, route acquire/release logs, HPD detection behavior, inherited boot display recognition, and backlight operations.
