# Research: sources/linux/drivers/video/fbdev/offb.c

## Purpose
`offb.c` implements the Open Firmware framebuffer driver. It exposes a firmware-initialized framebuffer as a Linux fbdev device when no native driver has taken over, using OF properties to discover geometry, depth, pitch, address, endian behavior, and palette quirks.

## Important APIs/Data Structures
`struct offb_par` stores palette MMIO pointers, palette type, blank state, pseudo palette, and framebuffer resource bounds. Palette hack types include ATI Mach64/Rage/Radeon/Avivo, IBM GXT2000, QEMU VGA, and simple DAC access. `offb_ops` provides default IOMEM fb operations plus destroy, setcolreg, set_par, and blank callbacks. Two platform drivers are registered: `bootx-noscreen` and `of-display`.

## Control Flow
Initialization checks `fb_get_options("offb")`, registers the BootX no-screen driver, and registers the OF display driver. Probing calls `offb_init_nodriver()`, which reads width, height, depth, linebytes, endian flags, and address-like properties, then uses OF address ranges and PCI fallback logic to choose a framebuffer address. `offb_init_fb()` reserves the framebuffer memory, allocates `fb_info`, fills fixed/variable mode data, maps framebuffer memory, initializes palette hacks for 8 bpp devices, allocates a cmap, acquires the aperture for the platform device, and registers the framebuffer. Palette and blanking callbacks either update pseudo-palette entries or poke hardware-specific palette registers. Removal unregisters the framebuffer, and fbdev destroy releases mappings/resources.

## Dependencies
The file depends on Open Firmware/device-tree APIs, OF address translation, platform devices, fbdev, aperture ownership, PCI helpers for some firmware nodes, and PPC BootX data when `CONFIG_PPC32` is enabled.

## Integration Points
It binds to OF nodes compatible with `display` and to a synthetic BootX no-screen platform path. It hands off ownership through aperture acquisition so native drivers can conflict-resolve. Palette hacks integrate with known firmware-initialized GPU families without requiring their full native drivers.

## Risks
Framebuffer address discovery is explicitly heuristic because OF does not expose one uniform property. Palette hack mappings are chipset-name and compatible-string dependent and can miss or mis-handle variants. Some paths map palette registers with offsets into `ioremap()` results, requiring careful unmap handling. The driver exposes firmware state rather than fully programming display timing, so correctness depends heavily on firmware setup.

## Test/Build Signals
Build requires OF and fbdev support, with optional PPC32 BootX and PCI paths. Runtime logs include `Using unsupported ...` and successful framebuffer registration on an OF node. Tests should cover 8/15/16/32 bpp setup, truecolor pseudo-palette writes, palette hacks and blank/unblank paths, big- and little-endian framebuffers, BootX no-screen fallback, and native-driver aperture conflicts.
