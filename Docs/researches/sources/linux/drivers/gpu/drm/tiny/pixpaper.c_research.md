# Research: sources/linux/drivers/gpu/drm/tiny/pixpaper.c

## Purpose
`pixpaper.c` is a DRM SPI driver for MayQueen PIXPAPER color e-ink panels. It initializes a controller with a large set of documented and reverse-engineered register values, exposes a 122x250 visible mode, and converts XRGB8888 framebuffer pixels into the panel's 2-bit color format.

## Important APIs/Data Structures
The file defines extensive `PIXPAPER_CMD_*` and field constants for panel, power, booster, PLL, temperature, VCOM, resolution, source/gate, and undocumented commands. `struct pixpaper_panel` embeds DRM KMS objects and SPI/GPIO handles. `struct pixpaper_error_ctx` carries the first SPI error through chained command helpers. `pack_pixels_to_byte()` classifies four XRGB8888 pixels into white/black/yellow/red two-bit values using channel thresholds.

## Control Flow
Probe sets SPI mode, bits-per-word, default frequency when missing, DMA mask, reset/busy/dc GPIOs, performs hardware initialization, creates mode config and KMS objects, registers DRM, and starts clients. Hardware init toggles reset, waits for busy, and sends a long sequence of configuration commands with waits between each. CRTC enable sends power-on and waits. Plane atomic update sends data-start, writes packed bytes for 250 rows by 32 bytes per row, powers on, sends display-refresh with AC VCOM, and waits. Disable sends power-off and waits.

## Dependencies
The driver depends on SPI, reset/busy/dc GPIOs, DRM shmem GEM and shadow helpers, atomic helpers, DMA mask setup, and controller behavior inferred partly from userspace examples.

## Integration Points
SPI ID is `pixpaper`; OF compatible is `mayqueen,pixpaper`. It exposes a SPI connector with a fixed 122x250 DRM mode but transmits 128-pixel-aligned rows to the panel buffer. DRM clients use default shmem fbdev helpers.

## Risks
Several command values are explicitly undocumented and may be panel-revision sensitive. The busy wait treats busy value `1` as ready and times out after 10 seconds; polarity mismatches would stall updates. Color thresholding is simple and lossy. Plane updates ignore damage granularity and rewrite the full panel buffer. A failed command suppresses subsequent commands through the error context.

## Test/Build Signals
Signals include successful SPI setup, hardware init without `err.errno_code`, fixed 122x250 mode enumeration, visible four-color rendering, busy-wait timeout warnings absent during normal refresh, and clean remove via DRM unplug/shutdown.
