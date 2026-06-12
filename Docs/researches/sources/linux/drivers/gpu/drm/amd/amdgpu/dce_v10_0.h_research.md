# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.h

## Purpose

`dce_v10_0.h` is the public declaration header for the DCE 10 AMDGPU display engine implementation. It exposes the DCE 10.0 and DCE 10.1 IP block descriptors and the helper used to disable the DCE hardware before or during broader device initialization/shutdown paths.

The header is intentionally small: it does not define register layouts or implementation structures. Those are kept in generated register headers and in `dce_v10_0.c`.

## Important APIs and Data Structures

- `extern const struct amdgpu_ip_block_version dce_v10_0_ip_block;` declares the DCE 10.0 AMDGPU IP block version object implemented by `dce_v10_0.c`.
- `extern const struct amdgpu_ip_block_version dce_v10_1_ip_block;` declares the DCE 10.1 variant, also implemented by the same C file and callback table.
- `void dce_v10_0_disable_dce(struct amdgpu_device *adev);` declares the external helper that disables VGA rendering and active DCE CRTCs when AtomBIOS reports a DCE engine.
- The only structural dependency named directly is `struct amdgpu_device`; the IP block declarations also require `struct amdgpu_ip_block_version` to be visible to translation units including this header.

## Control Flow

This header has no runtime control flow. It provides compile-time linkage between callers and the DCE 10 implementation. The normal flow is that board/ASIC selection code includes this header, references `dce_v10_0_ip_block` or `dce_v10_1_ip_block` when assembling the AMDGPU IP block list, and may call `dce_v10_0_disable_dce()` in display-disable paths.

The include guard `__DCE_V10_0_H__` prevents duplicate declarations when included from multiple AMDGPU compilation units.

## Dependencies

The header assumes the includer has access to AMDGPU type declarations for `struct amdgpu_ip_block_version` and `struct amdgpu_device`. It does not include those declarations itself, so it is intended for use inside AMDGPU driver source files that already include the common AMDGPU headers.

It depends on `dce_v10_0.c` providing exactly the declared symbols at link time.

## Integration Points

The IP block descriptors are consumed by AMDGPU ASIC bring-up code that selects display-engine implementations for DCE 10 hardware. The disable helper is an integration point for code that needs to quiesce legacy display hardware outside the normal `amd_ip_funcs` lifecycle.

The header is also included by `dce_v10_0.c` so the implementation is checked against its exported declarations.

## Risks

Because this header does not include prerequisite type declarations, include ordering matters. Including it in a context that lacks AMDGPU type definitions will produce build errors. Any mismatch between the declarations here and definitions in `dce_v10_0.c` would break linkage or type checking.

Adding new exported DCE 10 helpers here expands the cross-file ABI within the driver and should be done conservatively. The current minimal surface reduces coupling.

## Test and Build Signals

The primary signal is successful AMDGPU compilation and linkage with `dce_v10_0.c`. Consumers should be able to reference `dce_v10_0_ip_block`, `dce_v10_1_ip_block`, and `dce_v10_0_disable_dce()` without unresolved symbols. There are no direct unit tests for this header; runtime validation comes from successful DCE 10 IP block selection and display initialization.
