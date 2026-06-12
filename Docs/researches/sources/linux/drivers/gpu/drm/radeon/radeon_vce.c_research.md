# Research: sources/linux/drivers/gpu/drm/radeon/radeon_vce.c

## Purpose
- Manages Radeon VCE video encode firmware, memory, session handles, command-stream validation, ring packet emission, fences, tests, and power usage.
- Loads family-specific VCE firmware and accepts only known firmware/feedback versions.
- Validates VCE userspace command streams and patches relocations before scheduling.

## Important APIs/Data Structures
- Lifecycle APIs: `radeon_vce_init()`, `radeon_vce_fini()`, `radeon_vce_suspend()`, and `radeon_vce_resume()`.
- Session cleanup and test helpers: `radeon_vce_free_handles()`, `radeon_vce_get_create_msg()`, and `radeon_vce_get_destroy_msg()`.
- CS validation: `radeon_vce_cs_parse()` and `radeon_vce_cs_reloc()`.
- Ring commands: `radeon_vce_semaphore_emit()`, `radeon_vce_ib_execute()`, and `radeon_vce_fence_emit()`.
- Tests: `radeon_vce_ring_test()` and `radeon_vce_ib_test()`.
- `rdev->vce` stores firmware version, feedback version, VCPU BO, GPU address, handle array, file owners, image sizes, and delayed idle work.

## Control Flow
- Init selects Tahiti- or Bonaire-family firmware, scans firmware text for VCE firmware and feedback version strings, rejects unsupported versions, allocates/pins the firmware/stack/heap BO, and clears handle slots.
- Resume maps the VCE BO, zeroes it, loads firmware through VCE 1.0 helper or direct copy depending on family, then unmaps.
- CS parsing walks length-prefixed VCE commands, requires a session command, allocates or validates a handle, records create/destroy state, computes image size on create, validates reloc-backed encode/context/bitstream/feedback buffers, and frees handles on destroy or failed newly allocated submissions.
- Ring helpers emit VCE-native semaphore, IB, and fence command packets directly into `struct radeon_ring`.
- Idle work disables clocks/DPM when both VCE rings have no emitted fences; note-usage enables clocks and refreshes the idle timer.

## Dependencies
- Depends on Linux firmware/module APIs, DRM logging, `radeon.h`, `radeon_asic.h`, and `sid.h`.
- Uses VCE version-specific helpers such as `vce_v1_0_bo_size()`, `vce_v2_0_bo_size()`, `vce_v1_0_load_fw()`, and `vce_v1_0_get_rptr()`.
- Integrates with Radeon IB, fence, ring, semaphore, CS parser, relocation, and power-management infrastructure.

## Integration Points
- Command submission invokes `radeon_vce_cs_parse()` for VCE IB validation.
- Ring synchronization can use `radeon_vce_semaphore_emit()` through the semaphore backend.
- `radeon_test.c` uses create/destroy helpers for VCE ring sync and IB tests.
- File close paths call `radeon_vce_free_handles()` to destroy abandoned sessions.

## Risks
- Firmware version scanning is string based and rejects any unrecognized version even if otherwise compatible.
- Suspend refuses to proceed with active handles, so userspace encode sessions can block suspend.
- CS parsing is security-sensitive: relocation indices, buffer sizes, command lengths, and handle ownership must all be enforced.
- VCE command lengths are byte counts but parser advances in dwords; length alignment checks are critical.
- Power gating depends on fence counts for both VCE rings and can leave clocks on or off incorrectly if fence accounting is wrong.

## Test/Build Signals
- Build validates VCE packet constants, firmware declarations, and version helper prototypes.
- Runtime signals include firmware/feedback version logs, successful VCE ring and IB tests, accepted encode submissions, no handle collision errors, and clock transitions around VCE use.
