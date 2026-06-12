# Research: sources/linux/drivers/video/backlight/lm3630a_bl.c

## Purpose
`lm3630a_bl.c` drives the Texas Instruments LM3630A dual-bank backlight controller. It supports bank A/B control through I2C registers or PWM, interrupt fault reporting, and firmware-described LED sink mappings.

## Important APIs/Data Structures
`struct lm3630a_chip` stores the client, regmap, platform data, PWM device/state, optional IRQ workqueue, and bank backlight devices. Separate `backlight_ops` implement bank A and bank B update/readback. Platform data controls LED bank routing, initial/max brightness, PWM selection, and current settings.

## Control Flow
Probe creates regmap, parses firmware nodes or platform data, initializes the chip, optionally configures interrupts, and registers backlight devices for enabled banks. Update paths either apply PWM duty cycle or write bank brightness registers and toggle bank-enable bits, treating brightness below 4 as off. The IRQ handler schedules delayed work to read status and clears sleep/fault state.

## Dependencies
It depends on I2C, regmap, PWM, firmware node parsing, optional IRQ/workqueue support, and the backlight subsystem.

## Integration Points
The driver matches `ti,lm3630a` and I2C ID `lm3630a`. Firmware child nodes describe LED source routing and bank labels; userspace sees one or two backlight devices.

## Risks
Bank routing has several modes, including bank B tied to bank A, so invalid firmware can expose incorrect controls. PWM and register brightness paths have different readback semantics. IRQ setup creates resources that must be freed on remove.

## Test/Build Signals
Build requires I2C/regmap/PWM/backlight APIs. Runtime signals include parsed bank configuration, successful chip init writes, optional IRQ status logs, and correct bank-specific brightness behavior in both PWM and I2C modes.
