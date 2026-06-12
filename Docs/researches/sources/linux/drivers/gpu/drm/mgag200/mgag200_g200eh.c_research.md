# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_g200eh.c

## Purpose
`mgag200_g200eh.c` implements the G200EH server variant. It provides DAC/register initialization, EH-specific PLL search and lock-programming logic, a BMC-capable KMS pipeline, device limits, and the constructor used by PCI probe.

## Important APIs/Data Structures
- Public functions: `mgag200_g200eh_init_registers()`, `mgag200_g200eh_pixpllc_atomic_update()`, and `mgag200_g200eh_device_create()`.
- Private PLL check: `mgag200_g200eh_pixpllc_atomic_check()`.
- Device info: max 2048x2048, memory bandwidth cap 37500 MiB/sec, no BMC sync, I2C bits data 1/clock 0.
- `mgag200_g200eh_device_funcs` wires EH PLL check/update callbacks.

## Control Flow
The constructor allocates a plain `mga_device`, programs PCI options `0x00000120/0x0000b000`, maps resources, initializes common device state with EH info/functions, initializes DAC/register defaults, probes VRAM, initializes mode config, sets up primary plane/CRTC/BMC VGA output, resets mode config, and starts polling.

PLL check scans post, input, and feedback dividers against 33.333 MHz reference with 400 to 800 MHz VCO bounds, storing the closest values. PLL update disables and powers down pixel clock, selects PLL set C, writes EH PIX PLLC registers, re-enables the PLL, and loops up to 33 attempts while watching `MGAREG_VCOUNT` for lock.

## Dependencies
This file depends on common mgag200 device, mode, BMC VGA output, and register helpers. EH3 and EH5 reuse the exported register initialization and PLL update functions.

## Integration Points
`mgag200_drv.c` dispatches the G200_EH PCI ID here. `mgag200_g200eh3.c` and `mgag200_g200eh5.c` call `mgag200_g200eh_init_registers()` and reuse `mgag200_g200eh_pixpllc_atomic_update()`.

## Risks
- PLL update uses retry loops, udelays, and VCOUNT observation instead of a formal lock bit.
- PLL check has no explicit maximum tolerated clock delta.
- The BMC-capable output path is used even though `sync_bmc` is false, giving BMC fallback connector behavior without stop/start synchronization.
- Shared EH helpers must remain compatible with EH3/EH5 register layouts.

## Test/Build Signals
Build signals include exported helper references from EH3/EH5 resolving. Runtime signals include successful G200EH probe, valid EDID or fallback modes, stable PLL lock, and mode rejection above bandwidth limits.
