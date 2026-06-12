# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_display.c

## Purpose
Owns common Nouveau KMS setup and teardown, framebuffer validation/creation, display properties, vblank/scanout helpers, hotplug work, ACPI reprobe handling, suspend/resume, and dumb-buffer creation.

## Important APIs/Data Structures
Exports display lifecycle functions, `nouveau_framebuffer_new`, `nouveau_user_framebuffer_create`, `nouveau_framebuffer_get_layout`, vblank helpers, scanout position, and dumb create. `struct nouveau_display` stores backend callbacks, nvif display object, connector properties, suspend atomic state, and format modifier list.

## Control Flow
Display creation initializes DRM mode config, properties, size limits by GPU family, polling, nvif display, and then dispatches to nv04 or nv50 backend creation. Framebuffer creation validates pre-NV50 YUV constraints, decodes modifiers, checks block-linear or linear plane sizes, and initializes a GEM framebuffer. Hotplug events set pending connector bits, runtime-resume the device, reprobe changed connectors, and emit DRM hotplug events. Suspend saves atomic state when needed, disables display, and resume reinitializes and restores clients.

## Dependencies
Depends on DRM atomic/KMS/framebuffer/vblank/probe helpers, ACPI video notifications, Nouveau GEM, connector, CRTC, nv50/nv04 display backends, nvif display/head methods, and NVIDIA format modifier/tile helpers.

## Integration Points
Called by `nouveau_drm.c` during device init/fini, suspend/resume, and dumb buffer ioctl handling. Connector code uses the properties created here. DP hotplug IRQs flow into the display hotplug workqueue.

## Risks
Framebuffer modifier decoding must match GPU family and `format_modifiers`; incorrect block-linear sizing can allow out-of-bounds scanout. Runtime hotplug work must balance PM references. Headless mode skips most display paths. Atomic suspend state is only saved for non-runtime suspend.

## Test/Build Signals
Build with nv04 and nv50 display backends. Runtime signals include valid fb creation with modifiers, dumb buffer creation in VRAM/GART fallback, hotplug events, vblank enable/disable, ACPI display reprobe, suspend/resume with connectors attached, and CRC init on NV50+.
