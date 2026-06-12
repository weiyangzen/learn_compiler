# Research: sources/linux/drivers/gpu/drm/radeon/uvd_v1_0.c

## Purpose
`uvd_v1_0.c` implements first-generation Radeon UVD ring and hardware bring-up logic. It programs UVD firmware memory ranges, starts/stops the VCPU, emits fences and semaphores, and provides ring/IB self-tests.

## Important APIs/Data Structures
- Ring pointer APIs: `uvd_v1_0_get_rptr()`, `uvd_v1_0_get_wptr()`, and `uvd_v1_0_set_wptr()`.
- Lifecycle APIs: `uvd_v1_0_resume()`, `uvd_v1_0_init()`, `uvd_v1_0_fini()`, `uvd_v1_0_start()`, and `uvd_v1_0_stop()`.
- Command helpers: `uvd_v1_0_fence_emit()`, `uvd_v1_0_semaphore_emit()`, and `uvd_v1_0_ib_execute()`.
- Validation APIs: `uvd_v1_0_ring_test()` and `uvd_v1_0_ib_test()`.
- Uses `struct radeon_device`, `struct radeon_ring`, `struct radeon_fence`, `struct radeon_semaphore`, and `struct radeon_ib`.

## Control Flow
- Resume calls `radeon_uvd_resume()`, divides the UVD BO into firmware, heap, stack, and session regions, programs cache offsets/sizes, sets high address extension registers, and writes firmware start.
- Init temporarily raises UVD clocks, starts UVD, marks the ring ready, performs a ring test, programs semaphore timeout/control registers through the ring, applies family-specific workarounds, and lowers clocks again.
- Fence emission writes a memory fence packet followed by a trap packet to the UVD ring.
- Stop/fini paths disable the block and mark the ring unavailable.

## Dependencies
- Includes `linux/firmware.h`, `radeon.h`, `radeon_asic.h`, and `r600d.h`.
- Uses UVD register definitions, `PACKET0`, ring helpers, firmware BO fields under `rdev->uvd`, and family constants such as `CHIP_RV610`, `CHIP_RV740`, and `CHIP_RV770`.

## Integration Points
- Registered as the UVD implementation for older Radeon ASICs in the Radeon ASIC function tables.
- Shares firmware memory management with common Radeon UVD code through `radeon_uvd_resume()`.
- Exposes fence and semaphore operations to the Radeon scheduler/ring infrastructure.

## Risks
- Firmware BO layout and register offsets must match hardware expectations; wrong sizes can make VCPU boot fail.
- Ring tests rely on interrupts/fences and can hang if clocks or memory controller settings are wrong.
- Family-specific workarounds are narrow; removing them may regress old RV6xx/RV7xx devices.

## Test/Build Signals
- Build with Radeon UVD support enabled validates symbols and register definitions.
- Runtime logs should include successful UVD initialization and no ring-test or IB-test failures.
- Functional validation requires video decode, ring fence completion, suspend/resume, and old-chip family coverage.
