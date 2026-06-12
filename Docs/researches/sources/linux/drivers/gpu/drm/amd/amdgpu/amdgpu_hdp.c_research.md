# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.c

## Purpose
`amdgpu_hdp.c` provides common Host Data Path helpers. It registers HDP RAS support and dispatches HDP flush/invalidate operations either through ASIC-level callbacks or HDP block callbacks, with a generic flush implementation available through MMIO or ring emission.

## Important APIs/Data Structures
- `amdgpu_hdp_ras_sw_init` registers the HDP RAS block and initializes `adev->hdp.ras_if`.
- `amdgpu_hdp_generic_flush` writes `KFD_MMIO_REMAP_HDP_MEM_FLUSH_CNTL` either directly with `WREG32` or by emitting a write-register packet on a ring.
- `amdgpu_hdp_invalidate` dispatches to `adev->asic_funcs->invalidate_hdp` or `adev->hdp.funcs->invalidate_hdp`.
- `amdgpu_hdp_flush` dispatches to `adev->asic_funcs->flush_hdp` or `adev->hdp.funcs->flush_hdp`.

## Control Flow
RAS initialization is a no-op when no HDP RAS object is installed. Otherwise it registers the block, labels it `"hdp"`, marks it as `AMDGPU_RAS_BLOCK__HDP` with multi-uncorrectable type, and stores the common RAS interface. Generic flush checks whether a ring with `emit_wreg` is available: without a ring it writes the remapped HDP flush register directly and optionally reads NBIO memsize to post the write; with a ring it emits the write into command submission.

## Dependencies
The file includes `amdgpu.h`, `amdgpu_ras.h`, and `uapi/linux/kfd_ioctl.h` for the remapped HDP register constant. It depends on RAS registration, NBIO helper callbacks, ring write-register support, and device MMIO helpers.

## Integration Points
HDP flushing is used by command submission and memory-coherency paths before or after GPU work. KFD-related register remapping is used for the generic flush address. ASIC-specific HDP implementations can override both flush and invalidate behavior through `asic_funcs` or `hdp.funcs`.

## Risks
Flush/invalidate dispatch silently does nothing if neither callback table provides an implementation. Generic flush assumes the remap offset and KFD register constant are valid for the device. Direct MMIO flush needs posting to avoid write-combining/order issues, hence the optional NBIO read.

## Test/Build Signals
Runtime signals include successful HDP RAS registration, absence of command submission coherency faults, and working direct/ring flushes depending on whether a ring is supplied. Build signals include availability of KFD ioctl constants and callback members in AMDGPU device structures.
