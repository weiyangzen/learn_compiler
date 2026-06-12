# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_g200er.c

## Purpose
`mgag200_g200er.c` supports the G200ER variant. It initializes ER-specific DAC/register state, computes and programs ER PIXPLLC values, resets the tag FIFO during CRTC enable, builds a BMC-capable KMS pipeline, and exposes the constructor used by PCI probe.

## Important APIs/Data Structures
- Public constructor: `mgag200_g200er_device_create()`.
- Private helpers: `mgag200_g200er_init_registers()`, `mgag200_g200er_reset_tagfifo()`, PLL check/update, and ER-specific CRTC atomic enable.
- Device info: max 2048x2048, bandwidth cap 55000 MiB/sec, no BMC sync, I2C bits data 1/clock 0.
- PLL constants use 48 MHz reference, 1.056 to 1.488 GHz VCO, and output divider tables.

## Control Flow
Creation maps resources without calling `mgag200_init_pci_options()`, installs ER info/functions, initializes ER registers, probes VRAM, initializes mode config, builds the primary plane/CRTC/BMC VGA pipeline, resets config, and starts polling.

Atomic enable writes common format/timing, applies ER PLL update, resets the tag FIFO through a magic `MGAREG_MEMCTL` bit pulse, loads gamma, and enables display. PLL check scans reference divider, feedback divider, m-div table, and output divider for the closest pixel clock. PLL update disables pixel and remote-head clocks, selects PLL set C, powers down, writes ER PLL registers, and delays for settling.

## Dependencies
The file depends on delay helpers, DRM atomic/KMS helpers, common mgag200 mode/output helpers, and register constants. It uses the shared CRTC helper set except for atomic enable.

## Integration Points
`mgag200_drv.c` dispatches G200_ER to this constructor. The shared mode validation also applies the ER bandwidth cap. BMC VGA output gives fallback connector behavior.

## Risks
- The tag FIFO reset uses an undocumented magic bit and timing delay.
- The constructor does not program PCI options unlike several related variants; this is intentional if hardware defaults are required.
- PLL check lacks an explicit tolerance failure.
- The driver globally forces XRGB8888 client setup partly because 24-bit depth with 24 bpp is problematic on G200ER.

## Test/Build Signals
Build signals include ER constructor resolving from PCI dispatch. Runtime signals include successful ER probe, stable modes after tag FIFO reset, correct XRGB8888 fbdev/client setup, and rejection of modes over bandwidth limits.
