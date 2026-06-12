# Research: sources/linux/drivers/gpu/drm/sti/sti_vtg.c

## Purpose
`sti_vtg.c` implements the STMicroelectronics Video Timing Generator platform driver used by the STI DRM stack. It programs VTG timing registers from a `drm_display_mode`, exposes helpers for pixel and line coordinate conversion, and dispatches top/bottom field interrupts through a raw notifier chain to display clients.

## Important APIs/Data Structures
The public entry points are `of_vtg_find()`, `sti_vtg_set_config()`, `sti_vtg_register_client()`, `sti_vtg_unregister_client()`, `sti_vtg_get_line_number()`, and `sti_vtg_get_pixel_number()`. The private `struct sti_vtg` stores the MMIO base, per-output sync parameters, IRQ state, notifier head, and the DRM CRTC associated with vblank events. `struct sti_vtg_sync_params` carries hsync/vsync packed register values, while `vtg_regs_offs[]` maps the four sync outputs to their register offsets.

## Control Flow
`vtg_probe()` maps MMIO, gets the IRQ, initializes the notifier head, installs a threaded IRQ, and stores driver data. Mode programming flows through `sti_vtg_set_config()`, which calls `vtg_set_mode()`, resets the VTG, and enables interrupts. `vtg_set_mode()` writes total clocks/lines, computes the output window, calculates sync positions for HDMI, HD DCS, HDF, and DVO, then writes the per-output sync registers. IRQ top-half reads and clears `VTG_HOST_ITS`; the threaded handler translates the latched status into a top or bottom field event and calls registered notifiers.

## Dependencies
The file depends on Linux platform, OF, MMIO, notifier, and threaded IRQ APIs, plus DRM display-mode definitions and logging. It includes `sti_drv.h` and `sti_vtg.h`, and relies on device tree compatible `"st,vtg"`.

## Integration Points
Other STI DRM components discover the VTG with `of_vtg_find()` and register notifier blocks for field/vblank synchronization. The `crtc` pointer supplied at registration is passed as notifier data so display blocks can tie VTG events back to DRM state.

## Risks
Only progressive modes are explicitly programmed for bottom-field values; interlaced handling is partial and mostly limited to line-number conversion. Sync delays are hard-coded per output, so hardware revisions or alternate pipelines may need updated constants. The raw notifier chain and shared `crtc` field assume simple client lifetime and ordering.

## Test/Build Signals
Build coverage comes from compiling the STI DRM driver with this platform driver enabled. Runtime signals include successful probe logging, IRQ registration, vblank/top-field callbacks, and stable display timing after modesets. Useful fault signals are missing IRQ/MMIO resources, absent notifier callbacks, or bad sync positioning on HDMI/DVO output.
