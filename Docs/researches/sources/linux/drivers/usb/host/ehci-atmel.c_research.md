# Research: sources/linux/drivers/usb/host/ehci-atmel.c

## Purpose
This file is the Atmel/AT91 platform wrapper for the generic EHCI host-controller driver. It supplies clock management, resource mapping, optional HSIC setup, and platform-driver lifecycle while delegating EHCI protocol behavior to the shared EHCI core.

## Important APIs and Data Structures
- `struct atmel_ehci_priv` stores the interface clock, USB clock, and a `clocked` state flag in EHCI private data.
- `ehci_atmel_hc_driver` is initialized from the generic EHCI driver by `ehci_init_driver()`.
- `ehci_atmel_drv_overrides.extra_priv_size` appends Atmel private data to `struct ehci_hcd`.
- `atmel_start_clock()` and `atmel_stop_clock()` control clock enable state.
- `ehci_atmel_drv_probe()`, remove, suspend, and resume implement platform-driver lifecycle.

## Control Flow
- Module init checks `usb_disabled()`, initializes the copied EHCI `hc_driver`, and registers the platform driver.
- Probe obtains IRQ, coerces a 32-bit DMA mask, creates the USB HCD, maps the MMIO resource, obtains `ehci_clk` and `usb_clk`, assigns `ehci->caps`, enables clocks, and calls `usb_add_hcd()`.
- If the device-tree PHY mode is HSIC, probe writes `EHCI_INSNREG08_HSIC_EN` into an EHCI implementation-specific register.
- Remove removes the HCD, drops the HCD reference, and stops clocks.
- Suspend calls generic `ehci_suspend()` and disables clocks; resume enables clocks and calls `ehci_resume()`.

## Dependencies
- Depends on Linux clock, DMA mapping, platform device, OF, USB HCD, USB PHY, and `of_usb_get_phy_mode()` helpers.
- Includes `ehci.h` for shared EHCI structures and exported routines.
- Device tree matching uses `atmel,at91sam9g45-ehci`.

## Integration Points
- `CONFIG_USB_EHCI_HCD_AT91` selects this object in the host Makefile.
- The generic USB core calls the copied `hc_driver` methods after `usb_add_hcd()`.
- PM integration uses `SIMPLE_DEV_PM_OPS` and the generic EHCI suspend/resume helpers.
- HSIC mode integrates with hardware-specific registers outside the standard EHCI register set.

## Risks
- Clocks must be enabled before EHCI register access and disabled only after the HCD is removed or suspended.
- Probe error unwinding must stop clocks only after they were started and always put the HCD.
- The current remove order calls `usb_put_hcd()` before `atmel_stop_ehci()`, which relies on platform data still being retrievable; changes here need care.
- HSIC setup assumes register offset `0x90 + 8 * 4` is valid for matching Atmel hardware.
- A forced 32-bit DMA mask is a compatibility workaround and may need revisiting for richer DT DMA descriptions.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_EHCI_HCD_AT91` with EHCI core enabled.
- Probe success logs and creation of a USB bus under an Atmel EHCI node are runtime signals.
- PM tests should suspend/resume with devices attached and verify clocks are gated and restored.
- HSIC-specific validation should use a DT node whose PHY mode is `USBPHY_INTERFACE_MODE_HSIC` and confirm register programming plus enumeration.
