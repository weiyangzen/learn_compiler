# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/cik_dpm.h

## Purpose

`cik_dpm.h` is the public legacy-DPM header for CIK/Kaveri PM integration. In this subset it exposes the Kaveri SMU IP-block version object so ASIC setup code can register the legacy SMU/DPM block with the AMDGPU IP-block framework.

## Important APIs And Data Structures

The only symbol declared is:

`extern const struct amdgpu_ip_block_version kv_smu_ip_block;`

The declaration identifies a constant AMDGPU IP-block descriptor for the KV SMU. The descriptor type is `struct amdgpu_ip_block_version`, which is defined elsewhere in AMDGPU core headers and normally carries IP type/version metadata and callback tables.

## Control Flow

The header has no executable control flow. Its role is link-time wiring: a C file defining `kv_smu_ip_block` provides the IP block implementation, and users including this header can pass the descriptor to device/IP registration code.

## Dependencies

This header depends on `struct amdgpu_ip_block_version` being declared by the including source's prior headers. It uses only an include guard and does not include AMDGPU core headers itself.

## Integration Points

The key integration point is AMDGPU ASIC initialization for CIK/KV devices. The symbol declared here is the handle by which the Kaveri legacy SMU/DPM implementation participates in the driver's IP-block model. The legacy-DPM Makefile conditionally builds the corresponding implementation objects when CIK support is enabled.

## Risks

The minimal header is sensitive to include ordering. If a source includes it before the core IP-block type is visible, compilation fails. Renaming or changing the type of `kv_smu_ip_block` requires synchronized changes in the implementation and any ASIC setup code that registers it.

Because the object is an IP-block descriptor, an incorrect definition can break PM initialization, suspend/resume, or teardown for the affected legacy ASIC family even though the header itself is small.

## Test And Build Signals

Build with `CONFIG_DRM_AMDGPU_CIK` enabled to ensure the declaration, definition, and users link correctly. Useful signals include unresolved `kv_smu_ip_block`, incomplete type errors for `struct amdgpu_ip_block_version`, and CIK/KV probe failures where the SMU/DPM IP block is missing or fails initialization.
