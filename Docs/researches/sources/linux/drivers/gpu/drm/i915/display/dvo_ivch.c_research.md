# Research: sources/linux/drivers/gpu/drm/i915/display/dvo_ivch.c

## Purpose
- Implements i915 DVO operations for the Intel i82807aa IVCH panel/LVDS controller.
- Provides 16-bit I2C register access, detection, register backup/restore, panel fitting, DPMS, hardware-state query, register dumping, and cleanup.

## Important APIs/Data Structures
- Register macros define IVCH revision/base address, functionality enable bits, LCD interface format/depth, panel size, power status, panel fitting controls/ratios, GPIO registers, and BIOS scratch registers.
- `backup_addresses[]` lists registers saved at init and restored before power/mode operations.
- `struct ivch_priv` stores quiet-probe state, panel width/height, and register backups.
- `ivch_ops` exports the `intel_dvo_dev_ops` callback table.

## Control Flow
- Init allocates private state, reads `VR00`, verifies its base-address field matches `dvo->target_addr`, reads panel dimensions, backs up selected registers, and dumps initial state.
- Reset clears `VR10` then restores the backed-up registers in order, with `VR10` intentionally restored last.
- DPMS resets registers, toggles backlight GPIO and LCD/DVO enable bits, then polls panel power status up to roughly 100 ms plus an additional resync delay.
- Mode set resets registers, enables dithering for 18-bit panel interfaces, configures panel fitting ratios if adjusted mode differs from requested mode, and writes fitting control registers.
- Mode validation rejects pixel clocks above 112 MHz; detect always reports connected.

## Dependencies
- Depends on i915 DVO core types, DRM logging, I2C transfer APIs including `I2C_M_NOSTART`, and DRM display mode geometry.
- Built into i915 as a legacy DVO output adapter.

## Integration Points
- Used by i915 DVO probing on platforms with IVCH-attached panels.
- The backup/restore behavior compensates for BIOSes that do not restore DVO state after suspend.

## Risks
- Detect always returns connected after chip probe, so panel presence is not dynamically verified.
- The I2C read sequence uses unusual zero-length and no-start messages; adapter compatibility is important.
- Panel fitting ratio math divides by adjusted dimensions minus one and assumes valid nonzero mode geometry.
- Register restore and power sequencing are highly hardware-specific and delay-sensitive.

## Test/Build Signals
- Build verifies DVO callback and I2C API compatibility.
- Runtime validation requires IVCH hardware, successful base-address probe, suspend/resume restore, DPMS panel transitions, scaled and native modes, and debug register dumps.
