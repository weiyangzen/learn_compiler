# Research: sources/linux/drivers/gpu/drm/i915/display/intel_backlight.c

## Purpose

`intel_backlight.c` implements i915 panel backlight control. It translates user brightness to hardware levels, initializes platform-specific PWM or auxiliary backlight operations, exposes a Linux backlight class device when enabled, and coordinates backlight enable/disable/update during display modesets.

## Important APIs and Data Structures

- `scale()`, `clamp_user_to_hw()`, `scale_hw_to_user()`, and `scale_user_to_hw()` perform range conversions between userspace brightness and hardware/PWM values.
- Public helpers include `intel_backlight_invert_pwm_level()`, `intel_backlight_set_pwm_level()`, `intel_backlight_level_to_pwm()`, `intel_backlight_level_from_pwm()`, `intel_backlight_set_acpi()`, `intel_backlight_enable()`, `intel_backlight_disable()`, `intel_backlight_update()`, `intel_backlight_setup()`, `intel_backlight_destroy()`, and `intel_backlight_init_funcs()`.
- `struct intel_panel_bl_funcs` tables define generation-specific operations for BXT, CNP, LPT, SPT, PCH split, external PWM, VLV, i965, i9xx, and the generic PWM wrapper.
- Linux `struct backlight_ops intel_backlight_device_ops` implements `update_status` and `get_brightness`.
- Backlight state is stored in `connector->panel.backlight`, including level, min/max, PWM min/max, function tables, controller index, active-low flags, and optional `backlight_device`/`pwm_device`.

## Control Flow

`intel_backlight_init_funcs()` chooses the hardware backend based on connector type, platform, PCH generation, and eDP/DSI-specific backlight helpers. `intel_backlight_setup()` verifies VBT/quirk presence, calls the selected setup hook under `display->backlight.lock`, and marks the panel backlight present. Setup hooks read existing hardware registers or external PWM state, calculate max/min brightness from VBT or live registers, and record whether the PWM is already enabled.

Enable and disable are modeset operations. `intel_backlight_enable()` locks the backlight state and calls `__intel_backlight_enable()`, which clamps the saved level to the hardware minimum, invokes the backend enable hook, and updates the class-device power state. `intel_backlight_disable()` skips the vga_switcheroo transition case, updates device power, clears enabled state, and invokes the backend disable hook. Brightness changes from ACPI or the backlight class device scale user brightness, update `panel->backlight.level`, and call the backend set hook only when enabled.

The PWM wrapper applies brightness inversion before delegating to lower-level hardware operations. Generation-specific paths program different register families: legacy `BLC_PWM_CTL*`, PCH split CPU/PCH registers, VLV pipe registers, BXT/CNP PWM controller registers, utility pin control for BXT controller 1, or Linux PWM APIs for external DSI PWM.

## Dependencies

The file depends on Linux backlight, PWM, ACPI video, DRM file/print helpers, i915 connector/panel types, display MMIO helpers, runtime PM wrappers, display register definitions, DP AUX backlight, DSI DCS backlight, PPS backlight power hooks, PCI config access, and display quirks. Register constants come from `intel_backlight_regs.h`.

## Integration Points

- Panel and connector initialization call `intel_backlight_init_funcs()` and `intel_backlight_setup()`.
- Modeset code calls enable, disable, and update based on connector/CRTC state.
- ACPI brightness and Linux backlight sysfs use `intel_backlight_set_acpi()` and `intel_backlight_device_ops`.
- eDP may replace PWM with DP AUX backlight functions and may install `intel_pps_backlight_power`.
- DSI may use DCS backlight functions first, or VLV/CHV external PWM if DCS is unavailable.
- VBT data parsed by `intel_bios.c` supplies backlight presence, controller, frequency, active-low, and minimum brightness.

## Risks

Brightness scaling can underflow or divide incorrectly if min/max fields are uninitialized; the code has warnings, but setup must guarantee valid limits before use. Inverted brightness behavior depends on both module parameters and quirks, so backend hooks must avoid double inversion. Hardware sequencing is generation-specific and often disables an already-enabled register before reprogramming it; reordering can leave panels dark or produce flicker. External PWM operations can sleep, so lock and call-site contexts must remain compatible. The class-device callback takes the connection mutex and then the backlight lock indirectly through setters; lock-order changes elsewhere could introduce deadlocks.

## Test and Build Signals

Build signals include configurations with and without `CONFIG_BACKLIGHT_CLASS_DEVICE`; the header provides stubs for the disabled case. Runtime signals include DRM debug logs showing selected backend, initialized brightness/max, and backlight device registration. Useful tests include boot-time backlight readout, brightness sysfs updates, ACPI brightness keys, suspend/resume, modeset disable/enable, vga_switcheroo transitions, eDP AUX backlight fallback, DSI DCS/external PWM panels, and platforms spanning i9xx, VLV/CHV, PCH split, BXT, and CNP+.
