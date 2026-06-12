# Research: sources/linux/drivers/usb/host/ohci-st.c

## Purpose
`ohci-st.c` is STMicroelectronics platform glue derived from the generic OHCI platform driver. It manages multiple clocks, optional 48 MHz clock rate setting, power/reset controls, USB PHY initialization, and shared OHCI HCD registration.

## Important APIs/data structures
- `struct st_ohci_platform_priv` stores up to three clocks, optional `clk48`, power and soft-reset controls, and a PHY.
- `st_ohci_platform_power_on()` sequences power reset, soft reset, clock setup, PHY init, and PHY power-on.
- `st_ohci_platform_power_off()` asserts resets, powers down/exits the PHY, and disables clocks.
- OF match table includes `"st,st-ohci-300x"`.

## Control flow
Probe creates the HCD with extra private data, gets the USB PHY, enumerates clocks, optionally gets `clk48`, obtains reset controls, powers the controller on, maps MMIO, calls `usb_add_hcd()`, and enables wakeup. Remove removes the HCD, powers off, releases clocks, clears platform data, and drops the HCD. Sleep suspend calls `ohci_suspend()` and powers down; resume powers on and calls `ohci_resume()`.

## Dependencies
Depends on OF, common clock framework, reset controller framework, generic PHY framework, platform resources, USB OHCI platform data shape, and shared OHCI core.

## Integration points
Uses `ohci_init_driver()` with ST-specific product description and private data size. The local default `usb_ohci_pdata` routes generic platform-style power callbacks to ST-specific sequencing.

## Risks
Power-off asserts reset/power before PHY shutdown, so sequencing must match hardware expectations. Clock discovery stops at first non-defer error and then releases only previously obtained clocks. Optional reset controls may be NULL-compatible, so power helpers must tolerate absent lines. PHY init/power-on failure paths must unwind clocks and resets in the right order.

## Test/build signals
Build with ST OF, clock, reset, PHY, and PM sleep support. Runtime signals include `clk48` rate programming where present, correct reset/PHY/clock sequence, successful enumeration, clean probe deferral for missing resources, and suspend/resume restoring the controller.
