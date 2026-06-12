# Research: sources/linux/drivers/usb/atm/Kconfig

## Purpose
This file defines configuration options for USB DSL modem support layered on the Linux ATM stack. It exposes the common `usbatm` core and four mini-drivers: SpeedTouch, Conexant AccessRunner, ADI/Eagle, and a generic parameter-driven xusbatm driver.

## Important APIs and Data Structures
The important Kconfig symbols are `USB_ATM`, `USB_SPEEDTOUCH`, `USB_CXACRU`, `USB_UEAGLEATM`, and `USB_XUSBATM`. `USB_ATM` is a tristate menuconfig depending on `ATM` and selecting `CRC32`. The three hardware-specific drivers select `FW_LOADER` because they need firmware loading.

## Control Flow
When `USB_ATM` is enabled, the subordinate modem options become visible. Selecting a mini-driver causes the ATM Makefile to build that mini-driver, while `USB_ATM` builds the shared `usbatm` core. Help text documents expected userspace firmware extraction or module parameters for each driver.

## Dependencies
This file depends on the ATM subsystem symbol and firmware loader support for drivers that request firmware. It is sourced from the top-level USB Kconfig only inside the host-side `if USB` block.

## Integration Points
The symbols defined here directly feed `drivers/usb/atm/Makefile`. The mini-drivers integrate with `usbatm` through `struct usbatm_driver`, but that relationship is represented at build time by selecting both the common core and the selected hardware driver.

## Risks
Firmware availability is runtime-critical but Kconfig can only select `FW_LOADER`; it cannot ensure firmware files are installed. `USB_XUSBATM` is powerful but depends on correct module parameters and any required userspace initialization. If `ATM` is disabled, none of this menu is visible.

## Test and Build Signals
Kconfig tests should verify visibility under `USB && ATM`, automatic `CRC32` selection for `USB_ATM`, `FW_LOADER` selection for firmware-using mini-drivers, and module names matching the help text and Makefile object names.
