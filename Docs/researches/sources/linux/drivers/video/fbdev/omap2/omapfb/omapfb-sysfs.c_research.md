# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/omapfb-sysfs.c

## Purpose
`omapfb-sysfs.c` provides per-framebuffer sysfs attributes for the OMAP fbdev driver. It lets users inspect and change rotation type, mirroring, overlay attachment, per-overlay rotation, framebuffer memory size, physical/virtual addresses, and update mode.

## Important APIs/Data Structures
- Sysfs attributes are defined in `omapfb_attrs[]`: `rotate_type`, `mirror`, `size`, `overlays`, `overlays_rotate`, `phys_addr`, `virt_addr`, and `update_mode`.
- Public entry points are `omapfb_create_sysfs(struct omapfb2_device *fbdev)` and `omapfb_remove_sysfs(struct omapfb2_device *fbdev)`.
- `get_overlay_fb()` scans all OMAP fbdev instances to find the fb currently using an overlay.
- The handlers operate on `struct fb_info`, `struct omapfb_info`, `struct omapfb2_device`, `struct omap_overlay`, and `struct omapfb2_mem_region`.

## Control Flow
- Creation iterates all registered `fb_info` objects, obtains their device via `dev_of_fbinfo()`, and calls `device_create_file()` for each attribute. Removal mirrors that with `device_remove_file()`.
- `rotate_type` accepts only DMA and VRFB rotation. It rejects changes once the memory region has allocated storage, so rotation type must be chosen before framebuffer memory exists.
- `mirror` updates the per-fb mirror flag, revalidates `fb_var_screeninfo`, updates fixed info, and reapplies overlay changes.
- `overlays` parses a comma-separated overlay index list, rejects duplicate or already-owned overlays, detaches removed overlays, disables and applies detached overlays, appends new overlays, and reapplies framebuffer state when additions occurred.
- `overlays_rotate` parses a rotation value per attached overlay, requires the count to match, updates the rotation array, and reapplies overlay programming when changed.
- `size` synchronizes the attached display if possible, takes the memory-region write lock, rejects active mappings or enabled overlays sharing the region, then reallocates framebuffer memory.
- `update_mode` delegates to `omapfb_get_update_mode()` and `omapfb_set_update_mode()`.

## Dependencies
- Linux fbdev, sysfs/device, uaccess, platform device, parsing, and mm headers.
- OMAP fb and DSS headers plus local `omapfb.h`.
- Core OMAP functions implemented outside this file: `check_fb_var()`, `set_fb_fix()`, `omapfb_apply_changes()`, `omapfb_realloc_fbmem()`, `omapfb_get_update_mode()`, and `omapfb_set_update_mode()`.

## Integration Points
- Called by `omapfb_probe()` after framebuffer registration and by `omapfb_remove()` during teardown.
- The attributes directly affect DSS overlay ownership and memory allocation, so they integrate with both fbdev locking (`lock_fb_info`) and the OMAP device mutex (`omapfb_lock`).
- Attribute stores use memory-region locks/reference counters from `omapfb.h` to coordinate with mmap and overlay updates.

## Risks
- Overlay parsing uses `simple_strtoul()` over a comma-separated string and increments the pointer unconditionally, so malformed separators can be easy to mishandle.
- `store_overlays()` checks `ovlnum > fbdev->num_overlays`; valid indexes are normally `< num_overlays`, so the equality case is a boundary risk.
- `store_mirror()` updates `ofbi->mirror` before full validation and does not roll it back on later apply failure.
- `store_size()` must reject active mmaps and enabled overlays correctly; otherwise memory can be freed while still visible to users or hardware.
- Partial sysfs creation failure returns immediately without unwinding files already created for earlier fbs/attributes.

## Test/Build Signals
- Build coverage should include `CONFIG_FB_OMAP2` with sysfs and DSS headers available.
- Runtime checks should read all attributes under each framebuffer device and exercise writes for `mirror`, `overlays`, `overlays_rotate`, `size`, and `update_mode`.
- Negative tests should cover malformed overlay lists, overlay reuse across fbs, resizing while mapped, resizing while an overlay is enabled, and changing `rotate_type` after allocation.
- Successful tests should show overlay manager `apply()` calls succeeding after sysfs mutations.
