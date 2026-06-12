# Research: sources/linux/drivers/video/fbdev/cg3.c

## Purpose
`cg3.c` is the fbdev platform driver for Sun CGthree color framebuffers and the cgRDI variant. It provides 8-bit pseudocolor framebuffer access, Brooktree DAC color-map programming, blanking, mmap, and Sun fb ioctl compatibility.

## Important APIs/Data Structures
`struct cg3_regs` maps the Brooktree DAC and timing/control/status registers. `struct cg3_par` stores a spinlock, mapped registers, a software copy of the 256-entry RGB color map, flags, and SBUS IO-space. Static timing tables cover 66 Hz, 76 Hz, and cgRDI modes; `cg3_dacvals[]` initializes DAC control registers.

Key functions are `cg3_setcolreg()`, `cg3_blank()`, `cg3_rdi_maybe_fixup_var()`, `cg3_do_default_mode()`, `cg3_probe()`, and `cg3_remove()`.

## Control Flow
Probe allocates `fb_info`, fills `var` from OF, detects `cgRDI`, optionally parses an RDI `params` string for geometry, maps control registers and framebuffer RAM, unblanks the display, writes default timing/DAC values when firmware lacks width, allocates and installs a 256-entry color map, initializes `fix`, and registers the framebuffer.

Color-map updates keep a software RGB byte array because the CG3 hardware loads palette data in grouped 32-bit writes. Blanking toggles the video-enable bit in the control register under a spinlock. Mmap and ioctl paths delegate to SBUS helper functions with CG3-specific map/type values.

## Dependencies
The driver depends on fbdev, OF platform devices, SBUS helpers from `sbuslib.h`, Sun fbio constants, and SPARC MMIO helpers. It expects resource 0 to contain both register and RAM offsets.

## Integration Points
Open Firmware nodes named `cgthree` and `cgRDI` bind to the driver. Userspace integrates through `/dev/fb*`, colormap updates, mmap using `CG3_MMAP_OFFSET`, and legacy Sun `FBTYPE_SUN3COLOR` ioctls.

## Risks
Default timing selection relies on status-register monitor bits and static tables. The color-map packing is unusual and depends on the software copy being in sync with hardware. RDI parameter parsing is permissive and only updates dimensions when it recognizes a `WIDTHxHEIGHT-...` prefix. Unsupported status IDs abort probe when default programming is needed.

## Test/Build Signals
Build needs SPARC/SBUS fbdev support. Runtime validation should cover both `cgthree` and `cgRDI` OF names, palette writes across boundary indices, blank/unblank, default timing selection for 66/76 Hz, RDI geometry fixup, mmap, and `FBTYPE_SUN3COLOR` ioctl behavior.
