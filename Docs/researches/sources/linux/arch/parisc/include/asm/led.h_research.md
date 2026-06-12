# Research: sources/linux/arch/parisc/include/asm/led.h

## Purpose
Declares chassis/front-panel LED control interfaces for PARISC systems.

## Important APIs/Data Structures
Primary exported declarations: `register_led_driver`, `lcd_print`. Important macros/constants: `LED_H`, `LED7`, `LED6`, `LED5`, `LED4`, `LED3`, `LED2`, `LED1`, `LED0`, `LED_LAN_RCV`.

## Control Flow
No independent control flow; platform code exposes implementations while callers use the declared helpers or constants.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_CHASSIS_LCD_LED`.

## Integration Points
Used by platform management, heartbeat, and status-indicator code.

## Risks
Low functional risk to the kernel core, but incorrect wiring can regress operator-visible fault/status signaling.

## Test/Build Signals
Signals are build success and visible LED state changes on supported hardware.
