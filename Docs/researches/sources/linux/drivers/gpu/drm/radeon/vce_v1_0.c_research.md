# Research: sources/linux/drivers/gpu/drm/radeon/vce_v1_0.c

## Purpose
`vce_v1_0.c` implements first-generation Radeon VCE firmware preparation, BO sizing, resume/start, ring pointer access, and medium-grain clock gating. It handles signed firmware layout for Southern Islands/Trinity-era VCE hardware.

## Important APIs/Data Structures
- `struct vce_v1_0_fw_signature` describes the firmware signature header, chip IDs, keyselect, nonce, and signature values.
- Ring pointer APIs: `vce_v1_0_get_rptr()`, `vce_v1_0_get_wptr()`, and `vce_v1_0_set_wptr()`.
- Power/firmware APIs: `vce_v1_0_enable_mgcg()`, `vce_v1_0_load_fw()`, `vce_v1_0_bo_size()`, `vce_v1_0_resume()`, `vce_v1_0_start()`, and `vce_v1_0_init()`.
- VCE memory layout constants define 256 KiB firmware, 64 KiB stack, and per-handle data sizing.

## Control Flow
- Firmware loading picks a firmware chip ID from `rdev->family`, locates the matching signature entry, writes nonce and payload into the VCE BO, appends signature values, and stores `rdev->vce.keyselect`.
- Resume disables/initializes clock gating, programs VCE LMI/cache registers, partitions the BO into firmware/stack/data areas, writes keyselect, waits for firmware status, and enables trap interrupts.
- Start/init paths build on resume, initialize clocks/gating, and make the VCE ring usable.
- Ring pointer helpers select register pairs based on whether the ring is VCE1 or VCE2.

## Dependencies
- Includes `linux/firmware.h`, `radeon.h`, `radeon_asic.h`, `sid.h`, and `vce.h`.
- Uses VCE register definitions, Radeon family constants, endian helpers, ring structures, and `rdev->vce_fw` contents.

## Integration Points
- Used by Radeon ASIC callbacks for VCE 1.0 devices.
- Called by DPM through `vce_v1_0_enable_mgcg()` when VCE clock gating policy changes.
- Works with common Radeon VCE code through BO size, firmware load, resume, start, and ring pointer callbacks.

## Risks
- Firmware signature parsing is chip-ID sensitive; unsupported families return `-EINVAL`.
- BO layout and fixed offsets must match firmware expectations exactly.
- The code polls firmware status with fixed delays, so slow or failed firmware boot can manifest as resume/start failures.

## Test/Build Signals
- Build coverage requires VCE 1.0 symbols linked into Radeon.
- Runtime validation includes successful VCE firmware load/start, ring pointer updates, encode workload submission, and DPM clock-gating toggles.
