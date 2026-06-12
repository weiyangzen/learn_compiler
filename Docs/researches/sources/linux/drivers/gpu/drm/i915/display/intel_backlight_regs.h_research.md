# Research: sources/linux/drivers/gpu/drm/i915/display/intel_backlight_regs.h

## Purpose

`intel_backlight_regs.h` defines MMIO addresses and bit fields for i915 native backlight PWM control. It covers legacy display PWM registers, VLV pipe-specific PWM, PCH split PWM, BXT/CNP-style PWM controllers, histogram control, and utility pin routing used by some backlight controllers.

## Important APIs and Data Structures

- VLV pipe register macros: `VLV_BLC_PWM_CTL2(pipe)`, `VLV_BLC_PWM_CTL(pipe)`, and `VLV_BLC_HIST_CTL(pipe)`.
- Legacy PWM registers: `BLC_PWM_CTL2`, `BLC_PWM_CTL`, `BLC_HIST_CTL`, with fields for enable, combination mode, pipe selection, polarity, modulation frequency, duty cycle, and legacy mode.
- PCH split registers: `BLC_PWM_CPU_CTL2`, `BLC_PWM_CPU_CTL`, `HSW_BLC_PWM2_CTL`, `BLC_PWM_PCH_CTL1`, and `BLC_PWM_PCH_CTL2`.
- BXT/CNP controller macros: `BXT_BLC_PWM_CTL(controller)`, `BXT_BLC_PWM_FREQ(controller)`, and `BXT_BLC_PWM_DUTY(controller)`.
- Utility pin definitions: `UTIL_PIN_CTL` and fields for enable, pipe selection, PWM mode, polarity, direction, and data.

## Control Flow

This header has no executable flow. `intel_backlight.c` uses these definitions in its per-generation setup, get, set, enable, and disable hooks to read existing PWM state, compute hardware limits, route utility pins, program PWM frequency/duty, and toggle enable bits.

## Dependencies

It includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, and display base constants such as `VLV_DISPLAY_BASE`. It depends on common pipe/controller indexing conventions used by i915 display code.

## Integration Points

The register definitions are directly integrated into native PWM backlight implementations. VBT parsing supplies values such as frequency and controller index, while the macros here define where those values are programmed. Utility pin fields integrate with BXT controller 1 routing.

## Risks

Many fields are shared across generations but have subtly different semantics, especially `BLC_PWM_CTL` and `BLC_PWM_CTL2`. Incorrect duty-cycle masks can allow duty values larger than the period. Pipe/controller selection macros must match platform hardware layout; a wrong controller index can program the wrong PWM. Several comments document confusing naming and generation-specific reserved bits, so broad refactors should preserve the exact per-platform usage in `intel_backlight.c`.

## Test and Build Signals

Build signals are macro expansion through `intel_backlight.c`. Runtime validation includes correct PWM max/duty readout, panel brightness changes, active-low polarity behavior, utility pin PWM output on BXT controller 1, and absence of MMIO warnings on legacy, VLV, PCH split, and CNP/BXT-style platforms.
