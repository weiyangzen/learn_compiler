# Research: sources/linux/drivers/phy/motorola/Kconfig

## Purpose
This Kconfig file exposes the Motorola PHY driver options for CPCAP PMIC USB PHY support and Mapphone MDM6600 modem USB PHY support. It controls whether the two platform drivers in this directory are built into the kernel, built as modules, or omitted.

## Important APIs/Data Structures
The file defines `CONFIG_PHY_CPCAP_USB` and `CONFIG_PHY_MAPPHONE_MDM6600`. `PHY_CPCAP_USB` is a tristate option for CPCAP PMIC USB PHY support and selects both `GENERIC_PHY` and `USB_PHY`. `PHY_MAPPHONE_MDM6600` is a tristate option for the MDM6600 GPIO-controlled modem USB PHY and selects `GENERIC_PHY`.

## Control Flow
Kconfig evaluation gates visibility and buildability. `PHY_CPCAP_USB` requires USB support, IIO, and either `USB_MUSB_HDRC` enabled or absent. `PHY_MAPPHONE_MDM6600` requires Open Firmware, USB support, and GPIOLIB. Once enabled, the symbols are consumed by the directory Makefile to include the matching object files.

## Dependencies
`PHY_CPCAP_USB` depends on `USB_SUPPORT`, `IIO`, and the MUSB condition, and it selects generic PHY and legacy USB PHY infrastructure. `PHY_MAPPHONE_MDM6600` depends on `OF`, `USB_SUPPORT`, and `GPIOLIB`, and selects generic PHY infrastructure.

## Integration Points
The Makefile in the same directory maps these config symbols to `phy-cpcap-usb.o` and `phy-mapphone-mdm6600.o`. Device-tree compatible strings in the corresponding C files provide the runtime binding path after the build system includes the objects.

## Risks
Incorrect dependencies can expose drivers in configurations that cannot compile because required subsystems are missing. The CPCAP option has a specific MUSB dependency expression because the driver notifies MUSB through `musb_mailbox`; changing that relationship could break link-time or runtime integration.

## Test/Build Signals
Important build signals are `allyesconfig`, `allmodconfig`, and targeted builds with each symbol set to built-in, module, and disabled. Runtime signals are probe of `motorola,cpcap-usb-phy`, `motorola,mapphone-cpcap-usb-phy`, and `motorola,mapphone-mdm6600` devices when the options are enabled.
