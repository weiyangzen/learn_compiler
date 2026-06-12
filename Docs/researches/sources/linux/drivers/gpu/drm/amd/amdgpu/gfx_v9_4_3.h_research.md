# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.h

## Purpose
This header exposes the public entry points for the GFX 9.4.3 AMDGPU IP implementation. It does not define behavior directly; it lets other AMDGPU code register the GFX IP block and interact with the XCP-aware suspend/resume hooks implemented in `gfx_v9_4_3.c`.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version gfx_v9_4_3_ip_block` declares the IP block descriptor.
- `extern struct amdgpu_xcp_ip_funcs gfx_v9_4_3_xcp_funcs` declares the XCP per-instance callbacks.
- The include guard `__GFX_V9_4_3_H__` prevents duplicate declarations.

## Control Flow
There is no executable control flow in this header. Control enters the implementation through users of the exported `gfx_v9_4_3_ip_block` lifecycle callbacks or the exported `gfx_v9_4_3_xcp_funcs` suspend/resume callbacks.

## Dependencies
The header assumes the including translation unit has visibility of `struct amdgpu_ip_block_version` and `struct amdgpu_xcp_ip_funcs`. It deliberately avoids including larger AMDGPU headers, keeping compile coupling low.

## Integration Points
The declarations are the linkage boundary between the GFX 9.4.3 implementation and the AMDGPU IP discovery/partitioning code. The corresponding definitions live in `gfx_v9_4_3.c`.

## Risks
Because this header contains only extern declarations, the main risks are ABI-like drift: if the definitions change type or linkage in the C file, consumers will fail to build. Missing prerequisite type declarations in an includer can also break compilation.

## Test and Build Signals
Successful build of consumers confirms that the exported symbols and struct types match their definitions. There are no direct runtime tests for this header beyond successful registration and invocation of the referenced IP/XCP callbacks.
