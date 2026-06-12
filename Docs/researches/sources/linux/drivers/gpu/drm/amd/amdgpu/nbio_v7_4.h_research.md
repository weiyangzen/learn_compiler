# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.h

## Purpose

This header exposes NBIO 7.4 HDP flush, NBIO callback, and RAS objects to AMDGPU setup code.

## Important APIs/Data Structures

- `extern const struct nbio_hdp_flush_reg nbio_v7_4_hdp_flush_reg`
- `extern const struct amdgpu_nbio_funcs nbio_v7_4_funcs`
- `extern struct amdgpu_nbio_ras nbio_v7_4_ras`
- Include guard `__NBIO_V7_4_H__`

## Control Flow

The header has no runtime control flow; it declares objects implemented in `nbio_v7_4.c`.

## Dependencies

- Includes `soc15_common.h`.
- Depends on the matching implementation object for symbol definitions.

## Integration Points

- ASIC setup can install `nbio_v7_4_funcs` into `adev->nbio.funcs`.
- RAS setup can attach `nbio_v7_4_ras` for PCIE_BIF RAS operations.
- HDP code can use `nbio_v7_4_hdp_flush_reg`.

## Risks

- The exposed RAS object carries generation-specific behavior; selecting it for non-7.4 layouts can clear or read wrong BIF registers.
- The header does not distinguish Aldebaran from non-Aldebaran at the type level; that branching is entirely runtime in the C file.

## Test/Build Signals

- Link tests should resolve all three exported symbols.
- Runtime selection tests should ensure NBIO 7.4 devices attach both function and RAS tables when expected.
