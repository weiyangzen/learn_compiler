# Research: sources/linux/drivers/usb/usbip/Kconfig

## Purpose
This Kconfig file defines the build-time configuration surface for USB/IP core, virtual host controller, host-export driver, virtual USB device controller, controller scaling options, and debug logging.

## Important APIs and Data Structures
The relevant symbols are `USBIP_CORE`, `USBIP_VHCI_HCD`, `USBIP_VHCI_HC_PORTS`, `USBIP_VHCI_NR_HCS`, `USBIP_HOST`, `USBIP_VUDC`, and `USBIP_DEBUG`. The integer symbols bound the number of ports per virtual host controller and the number of virtual host controllers.

## Control Flow
There is no runtime control flow. Build selection starts with `USBIP_CORE`, which depends on networking and selects common USB/SGL helpers. The host, VHCI, and VUDC drivers depend on the core plus their respective USB host or gadget subsystems. Debug selection enables compile-time debug messages for USB/IP drivers.

## Dependencies
`USBIP_CORE` depends on `NET` and selects `USB_COMMON` and `SGL_ALLOC`. `USBIP_VHCI_HCD` and `USBIP_HOST` depend on `USBIP_CORE && USB`. `USBIP_VUDC` depends on `USBIP_CORE && USB_GADGET`. `USBIP_DEBUG` depends on `USBIP_CORE`.

## Integration Points
The symbols control objects declared in the local Makefile: `usbip-core`, `vhci-hcd`, `usbip-host`, and `usbip-vudc`. `USBIP_VHCI_HC_PORTS` and `USBIP_VHCI_NR_HCS` feed constants in `vhci.h`; `USBIP_DEBUG` feeds the `-DDEBUG` compile flag.

## Risks
Large controller or port counts increase memory and sysfs surface area and are bounded but still user-tunable. Enabling debug may expose verbose logs and timing changes. Selecting only core without endpoint drivers provides shared code but no usable USB/IP role by itself.

## Test and Build Signals
Build signals include the expected module names when selected as modules: `usbip-core`, `vhci-hcd`, `usbip-host`, and `usbip-vudc`. Configuration tests should confirm dependency enforcement and that debug builds compile with expanded `pr_fmt()` callsites.
