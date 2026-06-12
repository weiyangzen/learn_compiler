# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.h

## Purpose

This header exposes the public GFX11.0 AMDGPU IP block descriptor and one helper used to coordinate access to the GFX index mutex register. It is the small external interface for the much larger GFX11 implementation in `gfx_v11_0.c`.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version gfx_v11_0_ip_block`: exported GFX11 IP block descriptor used by AMDGPU IP discovery/registration.
- `int gfx_v11_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req)`: exported helper that requests or releases the hardware `CP_GFX_INDEX_MUTEX` on behalf of code that needs serialized indexed GFX register access.
- `__GFX_V11_0_H__`: include guard.

## Control Flow

The header has no runtime control flow. It only declares external interfaces. Runtime behavior of the mutex helper is implemented in `gfx_v11_0.c`, where it writes `CP_GFX_INDEX_MUTEX`, polls for ownership or release, and times out according to `adev->usec_timeout`.

## Dependencies

- Requires declarations for `struct amdgpu_ip_block_version`, `struct amdgpu_device`, and `bool` from the including context.
- The exported mutex helper depends on SOC15/GFX11 register access macros in its implementation, but those are not included here.

## Integration Points

- Included by GFX11-related source files, including the GFX11.0.3 RAS implementation, so they can call `gfx_v11_0_request_gfx_index_mutex` or reference `gfx_v11_0_ip_block`.
- Bridges common GFX11 code with variant-specific files such as `gfx_v11_0_3.c`.
- The helper API is useful when multiple firmware/driver paths need coordinated access to GRBM/GFX indexed register selection.

## Risks

- Like the GFX10 header, it relies on include order instead of including all required type definitions itself.
- If the mutex helper is called without respecting its request/release pairing, later indexed register access can time out or observe the wrong selected instance.
- The copyright line contains "dvanced Micro Devices", a minor source hygiene issue.

## Test/Build Signals

- Build should compile any includer with known `amdgpu_device` and `bool` types.
- Link should resolve both `gfx_v11_0_ip_block` and `gfx_v11_0_request_gfx_index_mutex`.
- Runtime validation for the helper is indirect: indexed GFX register accesses should succeed without timeout or cross-client corruption during GFX11 init, RAS, and debug/dump paths.
