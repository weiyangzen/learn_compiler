# Research: sources/linux/drivers/video/fbdev/ps3fb.c

## Purpose
`ps3fb.c` implements the PlayStation 3 framebuffer driver. It exposes XDR system memory as the fbdev surface, copies changed frames into GPU DDR video memory with LV1 hypervisor blits, flips display heads, tracks vblank, and integrates PS3 AV mode selection with the Linux framebuffer API.

## Important APIs/Data Structures
- `struct ps3fb_priv` is the global driver state: IRQ number, LV1 GPU context and memory handles, mapped `gpu_driver_info`, vblank wait queue/count, external flip counter, open count, blank/kick flags, and the refresh kernel thread.
- `struct ps3fb_par` is per-fb mode state: current and pending PS3 AV mode IDs, frame count, visible dimensions, DDR/XDR line sizes, frame sizes, fullscreen and visible offsets, and pan offset.
- `struct gpu_driver_info`, `struct display_head`, and `struct gpu_irq` mirror GPU-reported memory used for vblank and interrupt state.
- `ps3fb_modedb[]` maps PS3 broadcast, full-resolution broadcast, and VESA modes to `fb_videomode` entries.
- `ps3fb_ops` provides `.fb_open`, `.fb_release`, sysmem read/write/draw helpers, `.fb_check_var`, `.fb_set_par`, `.fb_setcolreg`, `.fb_pan_display`, custom `.fb_mmap`, `.fb_blank`, and ioctl handlers.
- PS3-specific user ABI includes `PS3FB_IOCTL_SETMODE`, `GETMODE`, `SCREENINFO`, `ON`, `OFF`, and `FSEL`, plus standard `FBIOGET_VBLANK` and `FBIO_WAITFORVSYNC`.

## Control Flow
- `ps3fb_probe()` opens the PS3 system bus device, selects an initial mode, allocates GPU memory/context through LV1 calls, maps driver-info/report areas, allocates framebuffer memory, initializes fbdev state, starts the refresh thread, requests the IRQ, and registers the framebuffer.
- Mode validation flows through `ps3fb_check_var()` -> `ps3fb_find_mode()` -> `ps3fb_cmp_mode()`, forcing ARGB8888, rejecting unsupported rotation/grayscale/nonstd layouts, bounding pan and memory use, and choosing a compatible native PS3 AV mode.
- `ps3fb_set_par()` recomputes DDR/XDR stride and frame layout, changes the PS3 AV mode through `ps3av_set_video_mode()` when needed, clears XDR memory, and clears DDR memory by repeated `ps3fb_sync_image()` blits.
- Regular updates are driven by `ps3fb_vsync_interrupt()`: vblank count is updated, `FBIO_WAITFORVSYNC` waiters wake, and the `ps3fbd` thread is kicked unless the display is blanked or external flipping is active.
- `ps3fbd()` syncs frame 0 under the console lock. Userspace can opt into external flip control with `PS3FB_IOCTL_ON/OFF` and select a frame with `PS3FB_IOCTL_FSEL`.
- `ps3fb_remove()` unregisters fbdev, stops the thread, tears down IRQs/mappings, releases LV1 resources, and closes the PS3 bus device.

## Dependencies
- Linux fbdev core, fbcon, sysmem fb helpers, vm mapping helpers, wait queues, atomics, kthreads, freezer, and user-copy APIs.
- PS3 architecture interfaces: `ps3_system_bus`, `ps3av`, `ps3gpu`, `ps3fb`, `lv1_gpu_*` hypervisor calls, `ps3_gpu_mutex`, and firmware-version checks.
- GPU command memory constants and AV mode bit definitions from PS3 headers.

## Integration Points
- Registers as a `ps3_system_bus_driver` named `ps3fb`.
- Integrates with fbcon through `register_framebuffer()`, `fbcon_update_vcs()`, and console locking around mode and sync operations.
- Provides vblank and PS3-specific ioctls to userspace.
- Maps the framebuffer through `ps3fb_mmap()` using `vm_iomap_memory()` after applying decrypted page protection.
- Synchronizes with the PS3 AV subsystem for video mute and mode changes.

## Risks
- Many operations depend on LV1 GPU calls; any failed allocation, blit, flip, or interrupt call leaves limited fallback.
- Global `ps3fb` state and a single global device model make multi-instance assumptions invalid.
- External flip reference counting uses atomics but misuse can suppress automatic syncing.
- Mode setup clears framebuffer memory and can be expensive for large modes or many frames.
- Correctness depends on firmware-version-specific XDR stride behavior and GPU alignment limits.
- Console locking around sync/mode operations is essential; incorrect locking can race fbcon updates.

## Test/Build Signals
- Build requires PS3 architecture support and PS3 fb/AV/GPU headers.
- Compile coverage should include ioctl switch cases, LV1 call prototypes, `ps3_system_bus_driver`, and fb helper macro compatibility.
- Runtime signals include successful probe logs, registered `ps3fb`, vblank wait success rather than `-ETIMEDOUT`, valid `PS3FB_IOCTL_SCREENINFO`, and visible mode switches through `PS3FB_IOCTL_SETMODE`.
- Error paths can be exercised by insufficient `ps3fb_videomemory.size`, failed LV1 calls, and invalid ARGB or oversize mode requests.
