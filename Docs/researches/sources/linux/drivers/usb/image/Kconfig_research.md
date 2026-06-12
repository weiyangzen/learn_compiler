# Research: sources/linux/drivers/usb/image/Kconfig

## Purpose
This Kconfig file defines the selectable USB imaging device drivers under the USB imaging submenu. It exposes support for the Mustek MDC800 digital camera and Microtek X6USB-class scanners.

## Important APIs/Data Structures
- `comment "USB Imaging devices"` creates the visible configuration section.
- `config USB_MDC800` is a tristate option for the Mustek MDC800 digital camera driver.
- `config USB_MICROTEK` is a tristate option for the Microtek X6USB scanner driver.
- `USB_MICROTEK` has `depends on SCSI`, reflecting that the scanner is exposed to the system as a SCSI generic device.

## Control Flow
There is no runtime control flow. The file controls build-time configuration: users or defconfigs choose `y`, `m`, or unset for each imaging driver, and the resulting symbols are consumed by the directory Makefile.

## Dependencies
- `USB_MICROTEK` depends directly on `SCSI`.
- The help text for `USB_MDC800` describes userspace access through a manually created `/dev/mustek` character device and gphoto-era tooling.
- The Microtek help text indicates integration with the SCSI generic path.

## Integration Points
- `CONFIG_USB_MDC800` maps to `mdc800.o` in the local Makefile.
- `CONFIG_USB_MICROTEK` maps to `microtek.o` in the local Makefile.
- These symbols become part of the broader USB driver configuration tree when this Kconfig is sourced by parent USB Kconfig files.

## Risks
- The help text describes old userspace setup conventions, including manual device-node creation; downstream documentation may need context for modern device management.
- `USB_MICROTEK` must not be enabled without SCSI support, or the scanner driver would lack its upper-layer integration.
- Both drivers are legacy hardware paths, so build coverage may be less common in modern defconfigs.

## Test/Build Signals
- Kconfig validation should show `USB_MDC800` as available as built-in or module when the parent USB imaging menu is reachable.
- `USB_MICROTEK` should only appear or be selectable when `SCSI` is enabled.
- Build checks should verify `CONFIG_USB_MDC800=m/y` produces `mdc800.o` and `CONFIG_USB_MICROTEK=m/y` produces `microtek.o`.
