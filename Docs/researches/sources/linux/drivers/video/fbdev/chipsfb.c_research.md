# Research: sources/linux/drivers/video/fbdev/chipsfb.c

## Purpose
`chipsfb.c` is a PCI fbdev driver for the Chips & Technologies 65550 graphics chip, primarily for older PowerMac/PowerBook-style systems. It initializes VGA-compatible indexed registers, maps framebuffer memory, supports fixed 800x600 operation in 8 or 16 bpp, and integrates optional PowerMac backlight handling.

## Important APIs/Data Structures
Indexed I/O register macros write extension, flat-panel, CRTC, graphics, sequencer, and attribute registers through fixed VGA ports. `struct chips_init_reg` plus arrays such as `chips_init_sr`, `chips_init_gr`, `chips_init_ar`, `chips_init_cr`, `chips_init_fr`, and `chips_init_xr` define the initial hardware programming sequence.

Fbdev operations are `chipsfb_check_var()`, `chipsfb_set_par()`, `chipsfb_setcolreg()`, and `chipsfb_blank()` with `FB_DEFAULT_IOMEM_OPS`. Static `chipsfb_fix` and `chipsfb_var` describe the default framebuffer.

## Control Flow
Module init rejects disabled modesetting or disabled `chipsfb` options, then registers a PCI driver. Probe removes conflicting apertures, enables PCI, validates BAR0, allocates `fb_info`, requests BAR0, enables PCI memory and I/O responses, optionally powers on the PowerMac backlight, maps the framebuffer, initializes fbdev state and hardware registers, and registers the framebuffer. Remove unregisters, unmaps, and releases the PCI region.

Mode setting is deliberately constrained: `check_var()` accepts only noninterlaced 8 or 16 bpp requests no larger than 800x600, then forces exactly 800x600. `set_par()` writes register values for either 8-bit pseudocolor or 15-bit truecolor-like 16 bpp and updates fbdev line length/visual/bitfields. Palette writes use VGA DAC ports.

## Dependencies
The driver depends on PCI, aperture helpers, fbdev IOMEM operations, VGA I/O port access (`inb`/`outb`), optional PowerMac backlight APIs, and PM suspend/resume if enabled.

## Integration Points
The PCI table matches `PCI_VENDOR_ID_CT` and `PCI_DEVICE_ID_CT_65550`. Userspace integrates through `/dev/fb*`, color-map updates, and mapped framebuffer memory. On big-endian systems the driver uses a big-endian aperture offset; on PowerPC it maps framebuffer memory write-combining.

## Risks
The driver can handle only one chip because it uses fixed global VGA I/O ports. It assumes 1 MB framebuffer size despite comments noting some machines have 2 MB. Blanking returns `1` to let generic fbdev black the colormap rather than powering down video. Probe manually enables PCI I/O because BARs do not declare I/O ports. Remove does not call `framebuffer_release()`, which is notable compared with many fbdev drivers.

## Test/Build Signals
Build coverage should include PCI fbdev and optional PM/backlight configurations. Runtime tests should verify PCI probe, framebuffer registration, 8 bpp and 16 bpp mode transitions, DAC palette writes, big-endian aperture behavior, suspend/resume blanking, and correct failure handling for missing BAR0 or mapping failures.
