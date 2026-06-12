# Research: sources/linux/drivers/gpu/drm/radeon/uvd_v2_2.c

## Purpose
`uvd_v2_2.c` provides UVD 2.2-specific fence, semaphore, and resume programming. It updates the UVD memory controller layout and chip-ID handoff for RV7xx through Southern Islands-era devices while delegating RV770 to the v1.0 memory-controller path.

## Important APIs/Data Structures
- `uvd_v2_2_fence_emit()` emits context ID, fence address, fence sequence, and trap commands.
- `uvd_v2_2_semaphore_emit()` emits wait/signal semaphore packets using shifted GPU address fields.
- `uvd_v2_2_resume()` programs firmware/heap/stack-session cache ranges and writes `UVD_VCPU_CHIP_ID`.
- Uses `struct radeon_device`, `struct radeon_ring`, `struct radeon_fence`, and `struct radeon_semaphore`.

## Control Flow
- Resume first routes `CHIP_RV770` to `uvd_v1_0_resume()`.
- Other families call `radeon_uvd_resume()`, program cache offsets/sizes from `rdev->uvd.gpu_addr`, set 40-bit address-extension registers, map `rdev->family` to a firmware chip ID, and write `UVD_VCPU_CHIP_ID`.
- Fence and semaphore helpers only append packets; they assume the caller locked and commits the ring.

## Dependencies
- Includes `linux/firmware.h`, `radeon.h`, `radeon_asic.h`, and `rv770d.h`.
- Depends on shared UVD constants such as `RADEON_UVD_HEAP_SIZE`, `RADEON_UVD_STACK_SIZE`, `RADEON_UVD_SESSION_SIZE`, and Radeon family enum values.

## Integration Points
- Used by Radeon ASIC callbacks for UVD generations that share the v2.2 packet and memory-controller protocol.
- Integrates with common Radeon fence/semaphore infrastructure through ring packet emission.
- Bridges firmware to hardware by writing the firmware-recognized chip ID.

## Risks
- Unsupported `rdev->family` returns `-EINVAL`, preventing UVD resume.
- Chip-ID mapping is firmware ABI; a wrong mapping can boot the wrong firmware path.
- Semaphore address bit slicing differs from v1.0 and must remain aligned with hardware packet format.

## Test/Build Signals
- Compile coverage comes from Radeon UVD builds for RV770/SI-era support.
- Runtime signals include successful UVD resume, fence completion, semaphore synchronization, and video decode across all mapped chip families.
