# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_g200ev.c

## Purpose
`mgag200_g200ev.c` supports the G200EV variant. It initializes EV DAC/registers, calculates and programs EV PIXPLLC values, forces high-priority level state during CRTC enable, builds a BMC-capable KMS pipeline, and exposes the device constructor.

## Important APIs/Data Structures
- Public constructor: `mgag200_g200ev_device_create()`.
- Private helpers: EV register init, `mgag200_g200ev_set_hiprilvl()`, PLL check/update, and EV CRTC atomic enable.
- Device info: max 2048x2048, bandwidth cap 32700 MiB/sec, no BMC sync, I2C bits data 0/clock 1.
- PLL constants use 50 MHz reference and VCO range 150 to 550 MHz.

## Control Flow
The constructor writes PCI options `0x00000120/0x0000b000`, preinitializes resources, installs EV info/functions, initializes registers, probes VRAM, initializes mode config, sets up primary plane/CRTC/BMC VGA output, resets config, and initializes polling.

PLL check searches post/input/feedback divisors for the closest clock. PLL update disables pixel clock, selects PLL set C, clears a PLL status bit, powers down, writes EV PLL registers, powers up, selects PLL output, restores status, and re-enables the clock. EV CRTC enable runs common register programming, PLL update, `hiprilvl` programming, gamma loading, and display enable.

## Dependencies
The file depends on common mgag200 helpers, DRM atomic/KMS helpers, delay helpers, and register definitions.

## Integration Points
`mgag200_drv.c` dispatches G200_EV here. Mode validation uses the EV bandwidth cap. DDC uses EV-specific I2C bit assignments from device info.

## Risks
- PLL programming toggles several DAC and memory-misc bits in a required sequence.
- No explicit PLL approximation tolerance exists.
- High-priority level is forced to zero without mode-dependent tuning.
- Wrong I2C bit assignments would break EDID for this variant.

## Test/Build Signals
Build signals include the EV constructor and callbacks resolving. Runtime signals include successful probe for PCI ID `0x530`, EDID over data/clock bits 0/1, stable clocks, and bandwidth-limit mode rejection.
