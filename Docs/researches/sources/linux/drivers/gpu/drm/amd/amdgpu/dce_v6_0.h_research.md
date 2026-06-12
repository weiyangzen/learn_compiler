# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.h

## Purpose

`dce_v6_0.h` is the public declaration header for the DCE 6 AMDGPU display engine implementation. It exposes the DCE 6.0 and DCE 6.4 IP block descriptors and the external helper for disabling DCE display hardware.

The header keeps the cross-file surface minimal. It does not include register definitions, callback tables, or implementation-specific structures; those remain in the DCE 6 C file and generated hardware headers.

## Important APIs and Data Structures

- `extern const struct amdgpu_ip_block_version dce_v6_0_ip_block;` declares the DCE 6.0 IP block descriptor implemented in `dce_v6_0.c`.
- `extern const struct amdgpu_ip_block_version dce_v6_4_ip_block;` declares the DCE 6.4 variant descriptor, also backed by the same implementation callbacks.
- `void dce_v6_0_disable_dce(struct amdgpu_device *adev);` declares the helper that disables VGA render and active CRTC master enables when DCE engine information is available.
- The declarations depend on `struct amdgpu_ip_block_version` and `struct amdgpu_device` being known in the including translation unit.

## Control Flow

There is no runtime control flow in this header. It provides declarations used by AMDGPU ASIC setup and display-disable code. A typical consumer includes the header, selects `dce_v6_0_ip_block` or `dce_v6_4_ip_block` for the ASIC IP list, and can call `dce_v6_0_disable_dce()` when display hardware must be quiesced outside the normal IP lifecycle.

The include guard `__DCE_V6_0_H__` prevents duplicate declarations during compilation.

## Dependencies

The header assumes the AMDGPU core type declarations are already visible. It does not include `amdgpu.h`, so include order is part of the local driver convention.

It depends on `dce_v6_0.c` defining the two IP block descriptors and the disable helper. No external libraries or generated register headers are directly included here.

## Integration Points

The IP block descriptors integrate DCE 6 display support into the AMDGPU IP discovery and initialization path. The disable helper is an integration point for code that needs to shut off legacy DCE display state before normal DRM mode setup or during device teardown.

`dce_v6_0.c` also includes this header, giving the compiler a consistency check between the public declarations and implementation definitions.

## Risks

The main risk is declaration drift: if the C file changes symbol names or function signatures without updating this header, users of the declarations will fail to build or link. Because prerequisite types are not forward-declared here, using the header without the usual AMDGPU includes will cause compile errors.

Expanding the header with implementation details would increase coupling between ASIC setup code and the DCE 6 implementation. Its current small surface is intentional.

## Test and Build Signals

Successful AMDGPU compilation and linkage are the direct validation signals. Consumers should resolve `dce_v6_0_ip_block`, `dce_v6_4_ip_block`, and `dce_v6_0_disable_dce()` with no unresolved-symbol errors. Runtime validation is indirect: ASIC setup must bind the right DCE 6 IP block, and display initialization or early-disable paths must call into the matching implementation.
