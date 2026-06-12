# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.h

## Purpose
This header exposes the JPEG v3.0 IP block descriptor to amdgpu ASIC discovery code.

## Important APIs/Data Structures
- `jpeg_v3_0_ip_block` is the sole exported descriptor for JPEG major 3 minor 0.

## Control Flow
There is no runtime control flow in this header. It provides the symbol declaration that lets version-selection code bind to the implementation in `jpeg_v3_0.c`.

## Dependencies
The declaration relies on `struct amdgpu_ip_block_version` being available from amdgpu core headers. No register constants are defined here; the implementation owns v3.0 register selection through included VCN headers.

## Integration Points
The descriptor integrates with the amdgpu IP block table. Once selected, the `.c` file supplies all lifecycle, ring, IRQ, and power callbacks.

## Risks
The header is intentionally narrow. Any external code needing v3.0-specific helpers would require new declarations; currently all helpers remain private to the implementation.

## Test/Build Signals
Build success confirms the descriptor is defined exactly once by the implementation. Runtime coverage is indirect through successful registration and initialization of the JPEG v3.0 IP block.
