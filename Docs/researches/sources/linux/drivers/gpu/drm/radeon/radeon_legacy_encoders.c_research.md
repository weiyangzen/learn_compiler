# Research: sources/linux/drivers/gpu/drm/radeon/radeon_legacy_encoders.c

## Purpose
This file implements legacy Radeon encoder support for LVDS, primary DAC, internal TMDS, external TMDS/DVO, and TV DAC outputs. It provides DRM encoder helpers for DPMS, prepare/commit, mode setting, detection, destruction, backlight support, and encoder creation from BIOS/object ids.

## Important APIs/data structures
- `radeon_add_legacy_encoder()` creates or extends `struct radeon_encoder` instances and attaches the correct DRM helper/function tables.
- `radeon_legacy_backlight_init()` registers native LVDS backlight support.
- LVDS helpers program panel power, PLL source, sequencing delays, scratch regs, and backlight state.
- DAC/TMDS/TV helpers program output routing registers, power bits, PLL tables, DVO setup, TV DAC setup, and connector load detection.
- Private encoder state uses `struct radeon_encoder_lvds`, `radeon_encoder_primary_dac`, `radeon_encoder_int_tmds`, `radeon_encoder_ext_tmds`, and `radeon_encoder_tv_dac`.

## Control flow
Encoder creation deduplicates by encoder enum, allocates `radeon_encoder`, sets possible CRTCs, switches on encoder object id, initializes the DRM encoder type, attaches helper funcs, and fetches BIOS/table private data. The common mode-fixup path sets the active device and applies panel native-mode fixup for LCDs. Each encoder family has prepare -> DPMS off, mode_set -> route CRTC and program registers, commit -> DPMS on. Detection paths temporarily save registers, force known DAC/TV conditions, sample comparator/GPIO bits, then restore state.

## Dependencies
The file depends on DRM modeset helper vtables, Linux backlight and ACPI video policy, Radeon ASIC/register macros, AtomBIOS and COMBIOS output lock/scratch/setup helpers, I2C support for external TMDS, and legacy TV programming in `radeon_legacy_tv.c`.

## Integration points
Connector setup uses `radeon_add_legacy_encoder()` via the prototype in `radeon_legacy_encoders.h`/`radeon_mode.h`. CRTC mode setting supplies the selected CRTC and adjusted mode before encoder mode_set. TV DAC mode setting calls `radeon_legacy_tv_mode_set()`. Backlight registration updates `rdev->mode_info.bl_encoder` for display power integration.

## Risks
The file contains many hardware-family conditionals and board/OEM quirks. Detection paths perturb live display registers and must restore every saved value. Some commit paths keep output locks enabled in code paths that look intentional but fragile. Native backlight registration is gated by ACPI policy and PMAC checks. External TMDS private I2C lifetime is owned by global I2C teardown, not encoder destruction.

## Test/build signals
Signals include successful creation of expected encoders from BIOS tables, connector load detection for VGA/TV, LVDS backlight device registration when native control is allowed, correct DPMS transitions, and clean encoder destruction. Build requires backlight, ACPI video, DRM helper, and Radeon legacy mode symbols.
