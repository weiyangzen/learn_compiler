# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.h

## Purpose
`smu7_clockpowergating.h` declares SMU7 clock/power-gating operations used by the SMU7 hardware manager and related power-management paths.

## Important APIs/data structures
- `smu7_powergate_vce()` and `smu7_powergate_uvd()` control multimedia engine power gating.
- `smu7_powergate_acp()` is declared for ACP power gating, though its implementation is not in the paired source file in this subset.
- `smu7_disable_clock_power_gating()` ungates clock/power-gated blocks.
- `smu7_update_clock_gatings()` applies packed clock-gating state changes.
- `smu7_powergate_gfx()` controls GFX CU power gating.

## Control flow
The header only defines the call surface. The implementation performs SMC message sequencing and amdgpu IP state changes.

## Dependencies
It includes `smu7_hwmgr.h`, which provides `struct pp_hwmgr`, SMU7 backend types, and related constants required by consumers.

## Integration points
SMU7 ASIC managers include this header to wire power-gating hooks into the common hardware-manager function table or to call these helpers from suspend/resume and multimedia activity paths.

## Risks
The declaration of `smu7_powergate_acp()` without a visible implementation in this subset means link coverage must come from another file outside the listed set. Callers need to treat `bgate` and `enable` booleans according to each function's documented semantics because `smu7_powergate_gfx()` uses `enable` while UVD/VCE use `bgate`.

## Test/build signals
Build/link tests should confirm all declared functions are defined in the configured build. Runtime validation should exercise each exported function through the hardware-manager callback table rather than only direct calls.
