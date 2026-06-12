# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.h

## Purpose

This header exposes GFX 9.4.2 helper entry points and the RAS object used by other AMDGPU code. It is the public interface for initialization, debug trap setup, power brake setup, EDC GPR workarounds, and RAS integration implemented in `gfx_v9_4_2.c`.

## Important APIs/Data Structures

- `gfx_v9_4_2_debug_trap_config_init(struct amdgpu_device *adev, uint32_t first_vmid, uint32_t last_vmid)`: enables debug trap behavior for a VMID range.
- `gfx_v9_4_2_init_golden_registers(struct amdgpu_device *adev, uint32_t die_id)`: applies common and die-specific golden register settings.
- `gfx_v9_4_2_init_sq(struct amdgpu_device *adev)`: initializes SQ behavior, including XNACK-related configuration when supported.
- `gfx_v9_4_2_set_power_brake_sequence(struct amdgpu_device *adev)`: configures GC throttle/power-brake stall sequencing.
- `gfx_v9_4_2_do_edc_gpr_workarounds(struct amdgpu_device *adev)`: runs shader-based GPR clearing workarounds when GFX RAS is active.
- `extern struct amdgpu_gfx_ras gfx_v9_4_2_ras`: exported RAS block wrapper.

## Control Flow

The header has no runtime control flow. It defines the compile-time contract used by callers and protects declarations with `__GFX_V9_4_2_H__`.

## Dependencies

Consumers must have declarations for `struct amdgpu_device`, `struct amdgpu_gfx_ras`, and `uint32_t`. The implementation relies on generated GFX 9.4.2 registers and AMDGPU RAS/GFX infrastructure, but those details remain hidden behind this header.

## Integration Points

- GFX/IP initialization code calls the golden-register, SQ, debug-trap, and power-brake helpers during hardware setup.
- RAS setup code references `gfx_v9_4_2_ras` to register count/status/watchdog operations.
- Reset or late-init paths may call `gfx_v9_4_2_do_edc_gpr_workarounds()` when RAS is enabled.

## Risks

- The header does not include prerequisite type headers, so incorrect include order can break compilation.
- The VMID range API relies on callers passing valid bounds; the implementation iterates from `first_vmid` to less than `last_vmid`.
- Exposing hardware setup helpers makes call ordering important: golden registers, SQ configuration, and RAS/workaround dispatches must occur only when the relevant device state is ready.

## Test/Build Signals

- Build signals are successful compilation and linkage of callers against the functions and `gfx_v9_4_2_ras` object.
- Runtime signals include successful initialization logs from the implementation, correct debug trap register programming for requested VMIDs, and functioning RAS callbacks.
