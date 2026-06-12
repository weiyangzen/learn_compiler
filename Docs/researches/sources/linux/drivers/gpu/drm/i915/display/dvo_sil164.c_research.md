# Research: sources/linux/drivers/gpu/drm/i915/display/dvo_sil164.c

## Purpose
This file implements Intel DVO operations for the Silicon Image SiI164 TMDS transmitter. It handles I2C probing, hotplug-like detection through the transmitter status register, minimal transmitter setup, power control, register dumping, and cleanup.

## Important APIs and Data Structures
- `const struct intel_dvo_dev_ops sil164_ops` is the operation table exported to the DVO framework.
- `struct sil164_priv` currently stores only `quiet`, used to suppress expected I2C failures during probe.
- `sil164_readb()` and `sil164_writeb()` are local byte access helpers built around `i2c_transfer()`.
- Local register and bit macros describe ID registers, power-down, input sync, hotplug, PLL filter, and power filter controls.

## Control Flow
- `sil164_init()` allocates private state, binds the adapter, reads `SIL164_VID_LO` and `SIL164_DID_LO`, validates the low bytes of the expected IDs, then enables normal debug output.
- `sil164_detect()` reads `SIL164_REG9` and reports connected when `SIL164_9_HTPLG` is set.
- `sil164_mode_valid()` accepts all modes and leaves clock validation to surrounding display code or hardware limits.
- `sil164_mode_set()` writes the basic enable/sync and PLL filter setup: `SIL164_REG8`, `SIL164_REG9`, and `SIL164_REGC`.
- `sil164_dpms()` reads `SIL164_REG8`, toggles `SIL164_8_PD`, and writes the result back.
- `sil164_get_hw_state()` reads the same power bit and returns whether the transmitter is powered.
- `sil164_dump_regs()` emits key transmitter register values through DRM debug logging.
- `sil164_destroy()` frees the private allocation and clears `dvo->dev_priv`.

## Dependencies
- Uses DRM debug logging from `<drm/drm_print.h>`.
- Depends on `intel_dvo_dev.h` and `intel_display_types.h` for DVO device contracts and allocation helpers.
- Requires Linux I2C message/adapter support through the `dvo->i2c_bus` path.

## Integration Points
- The i915 DVO probing path calls `sil164_init()` for a candidate I2C adapter and target address.
- Connector detect, DPMS, and mode set paths call the function pointers in `sil164_ops`.
- The debug dump hook is available to DVO diagnostics that call `.dump_regs`.
- The external transmitter is paired with the rest of the display pipe, which supplies pixel data and timings.

## Risks
- Probe validates only the low vendor/device bytes, which may be less robust than checking the full 16-bit IDs.
- `sil164_detect()` does not check the return value from `sil164_readb()`, so an I2C failure can leave `reg9` uninitialized.
- Mode validation is permissive; unsupported pixel clocks or signal configurations may only fail later.
- The mode programming is intentionally minimal and assumes the BIOS or default state leaves non-written registers usable.

## Test and Build Signals
- Build validation is normal i915 DVO compilation.
- Runtime debug output identifies successful initialization and I2C access failures.
- Hardware validation should cover I2C probe, hotplug status changes through `SIL164_9_HTPLG`, DPMS transitions, and a basic TMDS mode.
- Register dump output can confirm programmed values in `REG8`, `REG9`, and `REGC`.
