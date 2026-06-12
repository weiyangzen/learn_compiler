# Research: sources/linux/drivers/video/fbdev/udlfb.c

## Purpose
`udlfb.c` is the USB DisplayLink framebuffer driver. It creates a sysmem-backed fbdev device, tracks damaged regions, compresses changed pixels into DisplayLink USB commands, submits them via URBs, and exposes EDID/metrics sysfs interfaces.

## Important APIs/Data Structures
The file uses `struct dlfb_data` and URB node types from the DisplayLink header context, plus local `struct dlfb_deferred_free` for delayed framebuffer freeing. `dlfb_fix` defines the fixed fbdev template, while `dlfb_ops` combines generated deferred-sysmem operations with custom mmap, ioctl, open/release, blank, check_var, set_par, setcolreg, and destroy hooks.

Major helper groups include DisplayLink register-command encoders (`dlfb_set_register*()`, `dlfb_set_vid_cmds()`), video mode programming, VM open/close tracking, damage compression (`dlfb_trim_hline()`, `dlfb_compress_hline()`, `dlfb_render_hline()`), damage scheduling/workqueue handling, EDID retrieval/storage, mode-list setup, sysfs metrics, vendor descriptor parsing, USB probe/disconnect, and URB pool management.

## Control Flow
USB probe allocates and initializes driver state, validates/selects the bulk OUT endpoint, reads vendor descriptors, allocates URBs, allocates `fb_info`, fetches EDID/modes or falls back to standard modes, allocates/reallocates the framebuffer, sets an initial mode, creates sysfs attributes, registers the framebuffer, and stores interface data. Open enables deferred I/O when configured. mmap tracks VM opens/closes and can map either shadow/sysmem framebuffer memory or direct pages depending on configuration.

Writes and deferred I/O report damaged byte ranges or areas, which are merged under a damage lock and processed by workqueue. Damage handling walks changed scanlines, trims identical leading/trailing bytes against the backing copy, compresses pixel data into DisplayLink command streams, submits URBs, and updates render/send metrics. `set_par()` validates and applies mode changes, reallocating backing memory if required. Disconnect unregisters fbdev and removes sysfs, while destroy/free paths coordinate outstanding mappings, URBs, and delayed frees.

## Dependencies
The driver depends on USB core, fbdev deferred I/O/sysmem helpers, vm operations, workqueues, mutexes/spinlocks/atomics, EDID and fb mode helpers, DisplayLink protocol definitions, and userspace ioctls such as damage reporting. It is sensitive to kernel memory allocation and URB lifecycle APIs.

## Integration Points
The USB id table binds DisplayLink vendor class devices. Module parameters include `console`, `fb_defio`, `shadow`, and `pixel_limit`. Userspace can use standard fbdev access, mmap, DisplayLink-specific ioctls, binary `edid` sysfs attribute, and metric attributes such as bytes rendered, bytes identical, bytes sent, CPU cycles, and metrics reset.

## Risks
The driver coordinates concurrent fbdev access, mmap lifetime, deferred I/O, workqueue damage processing, USB disconnect, and URB completion; races here can become use-after-free or lost updates. Compression code does pointer arithmetic over framebuffer bounds and must preserve line alignment. Mode changes reallocate framebuffer memory while old mappings may still exist, requiring deferred frees. USB errors, missing EDID, pixel limits, and endpoint/vendor descriptor quirks all affect probe reliability. The `console` parameter can intentionally reject fbcon opens.

## Test/Build Signals
Build needs USB, fbdev sysmem/deferred-I/O helpers, and DisplayLink protocol headers. Runtime validation should cover probe/disconnect, no-EDID fallback modes, EDID sysfs read/write and mode refresh, framebuffer reallocation on mode change, mmap open/close lifetime, deferred I/O damage paths, ioctl damage paths, blank/unblank command emission, URB pool exhaustion/recovery, metrics counters/reset, `shadow` and `fb_defio` parameter combinations, `console=0`, and `pixel_limit` filtering.
