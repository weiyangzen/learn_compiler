# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_8.c

## Purpose
`smuio_v15_0_8.c` implements SMUIO v15.0.8 callbacks for ROM offsets, GPU clock counter, ROM clock-gating state reporting, die/socket identity, host-GPU XGMI detection, and package-type detection.

## Important APIs/data structures
- Exports `smuio_v15_0_8_funcs`.
- Defines masks for host-GPU XGMI, Ethernet switch, and custom HBM, though Ethernet/custom-HBM helpers are compiled out with `#if 0`.
- Uses `regROM_INDEX`, `regROM_DATA`, `regGOLDEN_TSC_COUNT_*`, `regCGTT_ROM_CLK_CTRL0`, and `regSMUIO_MCM_CONFIG`.
- Maps package bits `0x0` to `AMDGPU_PKG_TYPE_BB`, `0x8` to `AMDGPU_PKG_TYPE_CEM`, otherwise UNKNOWN.

## Control flow
ROM callbacks return offsets. `update_rom_clock_gating` is a no-op. Clock counter reading uses the upper/lower/upper rollover pattern under preemption disable. Clock-gating state reads ROM override state for non-APUs. Identity callbacks extract die, socket, topology, and package fields from MCM config.

## Dependencies
The file depends on AMDGPU core, `smuio_v15_0_8.h`, and SMUIO 15.0.8 generated offset/mask headers. It uses preemption control but does not explicitly include `<linux/preempt.h>` in this file.

## Integration points
The function table feeds generic AMDGPU SMUIO users for ROM access, topology reporting, package classification, clock counters, and clock-gating state.

## Risks
ROM clock-gating update is intentionally empty, so callers requesting a state change will not affect hardware. Package classification masks only bits `0xC`. Compiled-out helpers document potential topology features but are not active. If preemption helpers are not indirectly included, build portability can depend on header include order.

## Test/build signals
Build requires SMUIO 15.0.8 generated headers. Runtime signals include valid ROM offsets, monotonic clock counter, plausible die/socket/package reports, XGMI support detection, and stable behavior when ROM CG update is called as a no-op.
