# Research: sources/linux/drivers/gpu/drm/i915/display/dvo_ns2501.c

## Purpose
This file implements the Intel DVO device operations for the National Semiconductor NS2501 external DVO/LVDS controller. It probes the chip over I2C, accepts only a small set of known panel modes, programs reverse-engineered NS2501 register tables, and controls panel/output power for an internal laptop panel.

## Important APIs and Data Structures
- `const struct intel_dvo_dev_ops ns2501_ops` is the exported operation table consumed by the i915 DVO framework.
- `struct ns2501_priv` stores per-device private state: a `quiet` probe flag and the selected `struct ns2501_configuration`.
- `struct ns2501_configuration` describes a full mode-specific register program, including PLL values, sync control, scaler factors, display window positions, dithering, and output offsets.
- `struct ns2501_reg` is a simple `{ offset, value }` table entry used for fixed initialization and mode-agnostic register writes.
- `ns2501_readb()` and `ns2501_writeb()` are the local I2C byte accessors. They operate on `dvo->i2c_bus` and `dvo->target_addr`.

## Control Flow
- `ns2501_init()` allocates `struct ns2501_priv`, binds the I2C adapter to `dvo`, suppresses noisy I2C errors during probe, then reads vendor/device low bytes and validates them against `NS2501_VID` and `NS2501_DID`.
- `ns2501_detect()` always returns connected because the target is treated as a non-hotpluggable laptop display and the hardware detect bit is unreliable.
- `ns2501_mode_valid()` allows only 640x480@25.175 MHz, 800x600@40 MHz, and 1024x768@65 MHz.
- `ns2501_mode_set()` maps the requested resolution to one of three mode table entries, writes `regs_init`, writes `mode_agnostic_values`, then writes all mode-specific PLL, sync, scaler, and geometry registers.
- `ns2501_dpms()` uses the mode configuration saved by `mode_set()` to sequence output, bypass, backlight, and sync registers with sleeps between state transitions.
- `ns2501_get_hw_state()` reads `NS2501_REG8` and treats `NS2501_8_PD` as the enabled state.
- `ns2501_destroy()` frees `dvo->dev_priv`.

## Dependencies
- Uses DRM logging from `<drm/drm_print.h>`.
- Relies on `intel_dvo_dev.h` and `intel_display_types.h` for `struct intel_dvo_device`, DVO ops, and allocation helpers.
- Uses Linux I2C transfer primitives and register constants defined locally in this file.
- Depends on sleep timing through `msleep()` during DPMS sequencing.

## Integration Points
- The DVO framework calls `ns2501_ops` during DVO probing, mode validation, modeset, DPMS, state readout, and teardown.
- The selected `dvo->i2c_bus` and `dvo->target_addr` are supplied by the wider i915 DVO discovery path.
- Mode programming assumes the adjusted CRTC mode is already set up by the display pipeline; this file only programs the external bridge/scaler.
- The always-connected detection policy affects connector status for laptop panels and avoids hotplug-driven state changes.

## Risks
- Register programming is explicitly reverse-engineered and tuned for a 1024x768 panel, so unsupported panels or timings may fail or display incorrectly.
- `ns2501_dpms()` dereferences `ns->conf`; callers must have run `mode_set()` before enabling DPMS.
- I2C access can fail if the chip PLL is not active, which can make probing unreliable after firmware states that differ from the expected VBIOS setup.
- The mode whitelist prevents otherwise valid timings, and `MODE_ONE_SIZE` may be an imprecise failure reason.
- Power sequencing uses fixed sleeps and undocumented register behavior, so small ordering changes can affect old hardware.

## Test and Build Signals
- Build coverage comes from compiling the i915 DVO code with this source enabled.
- Runtime signals are DRM KMS debug messages from probe, mode validation, mode setting, and failed register accesses.
- Practical validation requires hardware with an NS2501 DVO controller and the three whitelisted modes.
- Useful smoke checks include probe success, connector reported connected, mode acceptance/rejection, DPMS off/on with backlight behavior, and `get_hw_state()` matching the panel state.
