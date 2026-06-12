# Research: sources/linux/drivers/usb/host/ohci-spear.c

## Purpose
`ohci-spear.c` is platform glue for ST SPEAr OHCI controllers. It is a compact wrapper that sets a DMA mask, enables one interface clock, maps resources, and delegates OHCI behavior to the shared core.

## Important APIs/data structures
- `struct spear_ohci` stores a single `struct clk *`.
- `spear_overrides` adds this private data to the generic OHCI HCD allocation.
- OF match table includes `"st,spear600-ohci"`.
- PM callbacks call `ohci_suspend()`/`ohci_resume()` around clock disable/enable.

## Control flow
Probe obtains IRQ, coerces the DMA mask to 32-bit, gets the clock, creates/maps the HCD, stores the clock in private data, enables the clock, and calls `usb_add_hcd()`. Remove removes the HCD, disables the clock, and releases the HCD. Suspend waits for OHCI state-change timing, suspends the shared HCD, then disables the clock; resume re-enables the clock and resumes OHCI.

## Dependencies
Depends on platform bus, OF matching, common clock framework, DMA mask setup, MMIO resource helpers, and shared OHCI core.

## Integration points
Uses `ohci_init_driver()` with only extra private size, so all URB, hub, interrupt, reset, and start behavior is generic. Device Tree selects this driver through its compatible string.

## Risks
Probe does not check `clk_prepare_enable()` return, so clock-enable failure may be missed. The error path logs `retval`; all exits must initialize it before `fail`. PM assumes the clock alone represents the controller's power state and does not handle reset lines or PHYs.

## Test/build signals
Build with SPEAr platform/OF and clock support. Runtime signals include successful clock enable, mapped MMIO and IRQ, device enumeration, clean clock disable on remove, and suspend/resume without register access while the clock is off.
