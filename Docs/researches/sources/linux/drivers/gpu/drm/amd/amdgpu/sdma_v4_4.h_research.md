# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.h

## Purpose

This header exposes the SDMA v4.4.0 RAS object implemented in `sdma_v4_4.c`. It exists so the main SDMA v4.0 implementation can select v4.4-specific RAS operations without exposing all helper internals.

## Important APIs and Data Structures

- `sdma_v4_4_ras`: external `struct amdgpu_sdma_ras` declaration. The object contains RAS hardware operations for querying and resetting SDMA v4.4.0 EDC counters.
- Include guard `__SDMA_V4_4_H__`.

No IP block descriptor or lifecycle function table is declared here. SDMA v4.4.0 still integrates through the v4.0 IP implementation in the listed source set.

## Control Flow

This header has no executable flow. Compile-time flow is limited to the include guard. Runtime flow starts when another file assigns `adev->sdma.ras` to `&sdma_v4_4_ras` and the common RAS framework later calls its operations.

## Dependencies

The declaration requires the including compilation unit to know `struct amdgpu_sdma_ras`, normally via AMDGPU SDMA or RAS headers. This header does not include those dependencies itself.

## Integration Points

- `sdma_v4_0.c` uses this declaration in `sdma_v4_0_set_ras_funcs()` for IP version 4.4.0.
- The symbol resolves to the object defined in `sdma_v4_4.c`.
- The common RAS framework reaches the implementation through `adev->sdma.ras`.

## Risks

- Include-order dependence can cause build failures if `struct amdgpu_sdma_ras` is not already visible.
- The header name may suggest a complete SDMA v4.4 driver, but it only declares RAS support in this source subset.
- Consumers must not assume this declaration applies to SDMA v4.4.2 and newer, which have their own implementation and header.

## Test and Build Signals

Successful compilation of `sdma_v4_0.c` with this header and successful linkage against `sdma_v4_4.c` validate the declaration. Runtime validation is indirect through SDMA RAS query/reset behavior.
