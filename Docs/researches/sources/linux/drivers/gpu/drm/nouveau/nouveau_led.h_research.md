# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_led.h

## Purpose
`nouveau_led.h` declares optional LED class support for NVIDIA logo LEDs exposed by Nouveau.

## Important APIs/Data Structures
`struct nouveau_led` stores the DRM device and embedded `struct led_classdev`. `nouveau_led()` returns `nouveau_drm(dev)->led`. When `CONFIG_LEDS_CLASS` is reachable, init/suspend/resume/fini functions are declared; otherwise inline no-op stubs are provided.

## Control Flow
The header lets core driver lifecycle code call LED functions unconditionally. Compile-time configuration selects real functions or no-op fallbacks.

## Dependencies
It depends on `nouveau_drv.h`, Linux LED class definitions, and the global `nouveau_drm` device state.

## Integration Points
`nouveau_led.c` implements the real hooks and stores the allocated object in `nouveau_drm.led`.

## Risks
The feature is optional; call sites must not assume a registered LED exists. The inline stubs must remain ABI-compatible with the real functions.

## Test/Build Signals
Build with `CONFIG_LEDS_CLASS=y/m/n` should succeed. Runtime signal is the presence or absence of a `nvidia-logo` LED class device based on GPIO discovery.
