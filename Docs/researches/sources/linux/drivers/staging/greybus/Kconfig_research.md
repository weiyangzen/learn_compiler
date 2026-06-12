# Research: sources/linux/drivers/staging/greybus/Kconfig

## Purpose
`Kconfig` defines the user-visible build configuration for Greybus staging drivers. It gates class drivers, bridged PHY drivers, Greybus audio modules, firmware/bootrom support, and the Arche platform driver behind appropriate kernel subsystem dependencies.

## Important APIs/data structures
- Top-level content is active only inside `if GREYBUS`.
- Defines tristate symbols including `GREYBUS_AUDIO`, `GREYBUS_AUDIO_APB_CODEC`, `GREYBUS_BOOTROM`, `GREYBUS_FIRMWARE`, `GREYBUS_HID`, `GREYBUS_LIGHT`, `GREYBUS_LOG`, `GREYBUS_LOOPBACK`, `GREYBUS_POWER`, `GREYBUS_RAW`, `GREYBUS_VIBRATOR`, `GREYBUS_BRIDGED_PHY`, and `GREYBUS_ARCHE`.
- Nested bridged PHY options include GPIO, I2C, PWM, SDIO, SPI, UART, and USB.

## Control flow
Kconfig selection starts with global `GREYBUS`; users then enable individual class drivers. `GREYBUS_BRIDGED_PHY` opens a submenu for bus-tunneling PHY drivers. Each selected symbol drives object inclusion in the Greybus `Makefile`.

## Dependencies
Audio depends on `SOUND` and `SND_SOC`; APBridge audio codec additionally depends on `GREYBUS_AUDIO`. Camera depends on media/flash LED support and is marked `BROKEN`. Firmware and SPI bridged PHY depend on `SPI`; HID on `HID` and `INPUT`; light on flash LED class; power on `POWER_SUPPLY`; GPIO on `GPIOLIB` and selects `GPIOLIB_IRQCHIP`; Arche depends on `USB_HSIC_USB3613` or `COMPILE_TEST`.

## Integration points
This file integrates Greybus drivers with `make menuconfig`, module naming help text, dependency resolution, and the `drivers/staging/greybus/Makefile` `obj-$(CONFIG_...)` rules.

## Risks
Help text contains stale copy/paste wording for loopback, saying it follows the debug log specification and naming `gb-log.ko`. Optional or broken features may appear selectable in unusual dependency combinations such as `COMPILE_TEST`.

## Test/build signals
Build signals are generated `.config` symbols and corresponding module objects. A valid Greybus build should include only objects whose subsystem dependencies are enabled.
