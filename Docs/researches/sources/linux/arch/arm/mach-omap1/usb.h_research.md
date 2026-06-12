# Research: sources/linux/arch/arm/mach-omap1/usb.h

## Purpose
Declares the OMAP1 USB initialization entry point and a few small USB-related constants/macros shared by board and platform code.

## Important APIs/data structures
- `omap1_usb_init(struct omap_usb_config *pdata)` declaration, with a no-op inline fallback when USB support is disabled.
- `is_usb0_device(config)` macro keyed off `CONFIG_USB_OMAP`.
- OHCI base address constants `OMAP1_OHCI_BASE`, `OMAP2_OHCI_BASE`, and `OMAP_OHCI_BASE`.

## Control flow
No direct control flow. The file selects whether `omap1_usb_init()` is a real symbol or an inline no-op based on `CONFIG_USB_SUPPORT`.

## Dependencies
Includes USB platform-data headers from the TI OMAP USB stack. It assumes consumers provide a populated `struct omap_usb_config`.

## Integration points
Used by board code to call into `usb.c` without ifdef clutter. The `is_usb0_device()` macro affects port-0 initialization behavior inside `usb.c`.

## Risks
The `is_usb0_device()` macro is intentionally simplified and the comment notes that the correct answer really depends on `hmc_mode` and OTG configuration. That means code using the macro inherits a deliberate approximation.

## Test/build signals
Build gating through `CONFIG_USB_SUPPORT` is the main signal. Runtime correctness depends on the implementation in `usb.c`, not the header itself.
