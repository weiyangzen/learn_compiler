# Research: sources/linux/drivers/gpu/drm/tve200/tve200_display.c

## Purpose
Implements TVE200 simple display pipe behavior: mode validation, hardware enable/disable, plane updates, and vblank interrupt handling.

## Important APIs and Data Structures
Exports `tve200_irq()` and `tve200_display_init()`. Static pipe callbacks include `tve200_display_check()`, `tve200_display_enable()`, `tve200_display_disable()`, `tve200_display_update()`, and vblank enable/disable functions. It uses `tve200_drm_dev_private`, `drm_simple_display_pipe`, DRM framebuffers, GEM DMA helpers, and TVE200 register macros from `tve200_drm.h`.

## Control Flow
Atomic check accepts only SIF/CIF, VGA, and D1 resolutions, requires dword-aligned framebuffer base addresses, and rejects pitches that differ from visible width times bytes-per-pixel. Enable prepares the clock, resets the hardware, constructs the control register from mode, bus flags, and framebuffer format, programs the DMA base, enables interrupts, and turns on vblank. Update changes the framebuffer base on plane updates. Disable turns off vblank, interrupts, DMA, and clock. The IRQ handler toggles vblank/start-active trigger behavior to work around sticky interrupt behavior.

## Dependencies
Depends on clocks, MMIO, DRM simple KMS helpers, GEM DMA framebuffer helpers, vblank helpers, format definitions, and OF graph/panel context.

## Integration Points
Called from `tve200_drv.c` modeset initialization. Shares device-private state and register definitions with `tve200_drm.h`.

## Risks
Only tightly constrained modes and pitches are supported. Reset timeout leaves enable partially attempted. The vblank toggle workaround is hardware-specific and easy to regress if interrupt bits change.

## Test and Build Signals
Signals include successful atomic modesets for supported modes/formats, rejected unsupported pitch/mode combinations, vblank event delivery, and clean disable without interrupt storms.
