# Research: sources/linux/drivers/video/fbdev/hecubafb.c

## Purpose
This file implements a virtual-system-memory fbdev driver for Hecuba/Apollo E-Ink display hardware. Board-specific platform code supplies the physical I/O callbacks, while this driver manages the framebuffer memory, deferred I/O, and Apollo command/data protocol.

## Important APIs/data structures
- `DPY_W`/`DPY_H` define the fixed 600x800, 1 bpp display.
- `hecubafb_fix` and `hecubafb_var` describe a mono packed-pixel framebuffer.
- `apollo_send_data()` and `apollo_send_command()` implement the controller handshake through `struct hecuba_board` callbacks.
- `hecubafb_dpy_update()` sends a complete framebuffer image between Apollo start/stop/display commands.
- Deferred I/O hooks call full-display updates for page-list, range, and area damage.
- `struct hecubafb_par` comes from `<video/hecubafb.h>` and stores board callbacks and send helpers.

## Control flow
Probe validates platform data, pins the board module, allocates zeroed vmalloc framebuffer memory, allocates `fb_info`, initializes fixed/variable data and private callbacks, enables deferred I/O with a one-second delay, registers fbdev, stores platform data, then calls the board `init()` hook. Writes to the virtual framebuffer trigger deferred or direct damage callbacks, which push the entire image to the Apollo controller. Remove cleans up deferred I/O, unregisters fbdev, frees memory, calls optional board remove, drops the board module, and releases fb_info.

## Dependencies
The driver depends on platform data from a board-specific driver, `<video/hecubafb.h>` for command constants and callback structures, vmalloc memory, fbdev deferred I/O, and module ownership management for the board driver.

## Integration points
The platform driver name is `hecubafb`. Board integration is mandatory through `dev->dev.platform_data` and must supply `set_data`, `set_ctl`, `wait_for_ack`, `init`, and optional `remove`. Userspace integrates through a fixed mono fbdev device with deferred sysmem operations.

## Risks
Every damage callback refreshes the full 600x800 buffer, which is simple but expensive for partial updates. The Apollo handshake relies entirely on board callbacks and can hang if `wait_for_ack()` never completes. In probe, a board `init()` failure jumps to the same label used before platform data is stored and after framebuffer registration, so changes must preserve cleanup ordering.

## Test/build signals
Build requires the Hecuba video header. Runtime signals are successful platform probe with board data, registered fbdev, board init success, deferred updates issuing Apollo command/data sequences, and remove calling board cleanup and freeing virtual memory.
