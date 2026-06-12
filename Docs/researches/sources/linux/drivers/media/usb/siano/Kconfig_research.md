# Research: sources/linux/drivers/media/usb/siano/Kconfig

## Purpose
Kconfig entry for Siano SMS1xxx USB MDTV receiver support.

## Important APIs/Data Structures
- `config SMS_USB_DRV` controls compilation of the USB transport driver.
- It is a `tristate` symbol and selects `MEDIA_COMMON_OPTIONS` and `SMS_SIANO_MDTV`.

## Control Flow
There is no runtime flow. During kernel configuration, the entry becomes available only when DVB core and DMA support are present, and it tolerates either disabled or enabled remote-control core through `depends on !RC_CORE || RC_CORE`.

## Dependencies
Depends on `DVB_CORE` and `HAS_DMA`, with optional compatibility for `RC_CORE`. It selects the common Siano core support used by `smsusb.c`.

## Integration Points
Feeds `CONFIG_SMS_USB_DRV` into the local Makefile, which builds `smsusb.o` and adds the Siano common include path.

## Risks
The transport driver is tightly coupled to the common Siano core selected here. If the select is removed or the include path changes, the USB file will fail to compile. DMA dependency is important because the USB path uses URB buffers managed for device I/O.

## Test/Build Signals
Configuration should allow `SMS_USB_DRV=m` when DVB core and DMA are enabled. Build signals include successful resolution of `smscoreapi.h`, `sms-cards.h`, and Siano core symbols.
