# Research: sources/linux/drivers/video/fbdev/sis/sis_main.c

## Purpose
`sis_main.c` is the main Linux fbdev driver body for SiS 300/315-family and XGI framebuffer devices. It owns PCI driver registration, device probing/removal, boot/module option handling, video ROM discovery, chipset posting for selected uninitialized cards, display bridge and monitor detection, fbdev callbacks, mode switching orchestration, blanking, panning, palette programming, vblank/ioctl handling, 2D engine setup, and the private offscreen video-memory heap used by legacy clients.

## Important APIs and Data Structures
- `sisfb_ops` exposes the fbdev surface: open/release, default MMIO read/write and mmap helpers, `sisfb_check_var`, `sisfb_set_par`, `sisfb_setcolreg`, `sisfb_pan_display`, `sisfb_blank`, accelerated fill/copy hooks, `cfb_imageblit`, sync, and ioctl handling.
- `sisfb_driver` is the PCI driver with `.name = "sisfb"`, the `sisfb_pci_table` from `sis_main.h`, and `sisfb_probe`/`sisfb_remove`.
- `struct sis_video_info` is the per-device state carrier accessed through `fb_info->par`; this file fills chip identity, MMIO/VRAM mappings, mode state, bridge flags, monitor data, heap state, acceleration state, and the embedded `SiS_Pr` backend state.
- `struct SiS_Private` is passed into the shared mode-setting backend via calls such as `SiSRegInit`, `SiSSetMode`, `SiS_HandleDDC`, `SiS_GetModeID_LCD`, and mode timing helpers.
- `struct SIS_HEAP`, `struct SIS_OH`, and `struct SIS_OHALLOC` implement a simple free/used list allocator for offscreen VRAM. Public wrappers are `sis_malloc()` and `sis_free()`, while card-local allocation uses `sis_int_malloc()` and `sis_int_free()`.
- User ABI data includes `struct sis_memreq`, `struct fb_vblank`, `struct sisfb_info`, and `struct sisfb_cmd`, handled by `FBIO_ALLOC`, `FBIO_FREE`, `FBIOGET_VBLANK`, `SISFB_GET_INFO`, `SISFB_COMMAND`, and related legacy ioctl variants.
- The file consumes static configuration tables from `sis_main.h`, especially `sisbios_mode`, `sisfb_vrate`, CRT2 type/TV type tables, DDC timing tables, LCD panel tables, and custom timing tables.

## Control Flow
- Initialization starts at `sisfb_init()` for built-in use or `sisfb_init_module()` for module use. Both normalize parameters into the static `sisfb_*` variables and call `pci_register_driver()`.
- `sisfb_probe()` rejects disabled-by-option devices, removes conflicting apertures, allocates `fb_info`, initializes `struct sis_video_info`, records PCI identity and resources, initializes register I/O through `SiSRegInit`, optionally finds/copies the video ROM, detects custom timing cases, optionally POSTS supported uninitialized SiS 300/XGI cards, determines VRAM size, enables linear addressing/MMIO, reserves and maps VRAM/MMIO, initializes the offscreen heap, detects CRT1/CRT2/video bridge state, validates or selects a default mode, sets up `fb_info`, allocates the color map, registers the framebuffer, and links the card into `card_list`.
- Mode selection flows through `sisfb_search_mode()`/`sisfb_search_vesamode()` for parameters, `sisfb_validate_mode()` for chipset and output compatibility, `sisfb_search_refresh_rate()` for backend refresh indices, and `sisfb_verify_rate()` for EDID-derived monitor limits.
- Runtime mode changes enter through `sisfb_check_var()` and `sisfb_set_par()`. `sisfb_do_set_var()` resolves a supported BIOS mode, calls `sisfb_set_mode()`, updates pitch/base/depth state, and caches the last selected refresh rate.
- `sisfb_set_mode()` unlocks sequencer registers, runs `sisfb_pre_setmode()`, calls the backend `SiSSetMode()`, then runs `sisfb_post_setmode()` to update output flags, blanking state, TV offsets, acceleration state, and engine setup.
- Display movement uses `sisfb_pan_display()` and `sisfb_pan_var()`, which compute a framebuffer base offset and program CRT1/CRT2 base registers.
- Device detection includes CRT1 DDC/sense, bridge type detection in `sisfb_get_VB_type()`, connector detection in `sisfb_detect_VB_connect()`, bridge-specific TV/LCD sensing, LCD type decoding, PDC/EMI save, and EDID parsing in `sisfb_interpret_edid()`.
- Teardown in `sisfb_remove()` unmaps VRAM/MMIO, releases memory regions, frees ROM memory, drops PCI device references, removes write-combining state, disables a device that the driver enabled, unregisters the framebuffer, and releases `fb_info`.

## Dependencies
- Kernel fbdev, PCI, module parameter, aperture, memory mapping, user-copy, capability, and I/O APIs are used throughout.
- The file includes `sis.h`, `sis_main.h`, and `init301.h`; most register macros, bridge flags, chip IDs, ioctl constants, acceleration helpers, and shared mode-setting functions come from those headers or their associated implementation units.
- Hardware access depends on low-level register helpers such as `SiS_GetReg`, `SiS_SetReg`, `SiS_SetRegANDOR`, `SiS_GetRegByte`, `MMIO_IN32`, `MMIO_OUT32`, `readl`, and `writel`.
- Acceleration integration depends on `fbcon_sis_fillrect`, `fbcon_sis_copyarea`, `fbcon_sis_sync`, `sisfb_initaccel`, and `sisfb_syncaccel`.
- ROM and mode backend dependencies include `SiSDetermineROMLayout661`, `SiSSetMode`, `SiS_HandleDDC`, `SiS_GetModeID_LCD`, `SiS_GetModeID_TV`, `SiS_GetModeID_VGA2`, `sisfb_mode_rate_to_dclock`, and `sisfb_mode_rate_to_ddata`.

## Integration Points
- Registers as a PCI framebuffer driver and exposes devices through Linux fbdev after `register_framebuffer()`.
- Provides user-space ABI through fbdev ioctls for VRAM allocation/free, vblank status, current driver/card information, TV position offsets, CRT1 switching, and locking.
- Cooperates with other framebuffer drivers through `aperture_remove_conflicting_pci_devices()` and VRAM/MMIO `request_mem_region()` reservations.
- Supplies callback functions used by the shared SiS mode-setting code to read/write northbridge, LPC, and MIO PCI configuration registers.
- Bridges the static mode tables in `sis_main.h` to the shared hardware mode code by converting fbdev `fb_var_screeninfo` requests into SiS BIOS mode numbers and refresh indices.
- Maintains a first-card global heap pointer for older DRM behavior while also storing a per-card heap in `struct sis_video_info`.

## Risks
- The file performs extensive direct hardware register programming; wrong chip/bridge flags can blank displays, program invalid timings, or corrupt engine/queue state.
- Several paths rely on BIOS ROM contents and legacy tables. Missing, malformed, or mismatched ROM data changes behavior in POST, timing, bridge, and panel setup.
- The offscreen heap allocator is custom and global compatibility support assumes the first card for old clients; multi-card behavior is explicitly limited.
- `sisfb_remove()` does not restore the original text mode, and the code states this is not supported on many bridge-equipped machines.
- EDID parsing and monitor range fallback are conservative but incomplete; unsupported or corrupt EDID can lead to warnings rather than hard rejection of unsafe refresh choices.
- Chip posting and VRAM size probing write test patterns into mapped framebuffer memory and depend on architecture/chip-specific assumptions.
- Many branches are gated by `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `MODULE`, and architecture checks, so compile coverage can differ substantially between builds.

## Test/Build Signals
- Build signals are primarily compile-time: the file emits a preprocessor warning if neither `CONFIG_FB_SIS_300` nor `CONFIG_FB_SIS_315` is enabled, and large sections only compile under those options.
- Module builds expose many `module_param()` entries and `MODULE_PARM_DESC()` strings; built-in builds use `fb_get_options("sisfb", ...)` and `sisfb_setup()`.
- Runtime success signals are kernel log lines for ROM presence, VRAM/MMIO mapping, heap start/size, bridge/LCD/TV detection, default mode, acceleration and y-panning status, and framebuffer registration.
- Runtime failure signals include `-ENODEV`, `-ENXIO`, `-ENOMEM`, `-EIO`, and `-EINVAL` returns from probe, mode validation, mapping, POST, and framebuffer registration paths.
- No standalone tests are present in this file; practical validation requires kernel build coverage across the relevant config combinations plus boot/module probing on supported hardware or an equivalent hardware test environment.
