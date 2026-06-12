# Research: sources/linux/drivers/leds/leds-qnap-mcu.c

## Purpose
This driver registers LED class devices for LEDs controlled by QNAP MCU firmware. It supports per-drive red error LEDs, an optional USB blue LED, and a two-color status LED pair.

## Important APIs/Data Structures
`struct qnap_mcu_err_led`, `struct qnap_mcu_usb_led`, and `struct qnap_mcu_status_led` wrap `led_classdev` instances with MCU state. `struct qnap_mcu_status` groups the red and green status LEDs because the MCU encodes the pair as a single command byte. The driver uses `qnap_mcu_exec_with_ack()` and variant data from `struct qnap_mcu_variant`.

## Control Flow
`qnap_mcu_leds_probe()` obtains the parent MCU and platform variant. It registers one error LED per drive, the optional USB LED, and the red/green status LEDs. Brightness callbacks translate LED on/off requests into MCU mode enums and send `@R` or `@C` commands. Blink callbacks quantize requested delays into MCU-supported fast/slow modes and update cached mode state before sending commands.

## Dependencies
The file depends on the QNAP MCU MFD interface, LED class framework, platform bus, and `uapi/linux/uleds.h` for LED name sizing.

## Integration Points
This is a child platform driver named `qnap-mcu-leds`; its parent supplies `struct qnap_mcu` driver data and platform variant data. User space interacts through standard LED brightness and blink sysfs attributes, while the MCU protocol receives compact command bytes.

## Risks
The status LED pair has constrained hardware states, so mixed blink rates collapse to a default fast-both encoding. Blink requests are ignored when an LED is off. Brightness-on requests intentionally preserve an existing blink mode, which can surprise callers expecting brightness to force steady-on. USB LED commands share a byte with buzzer control in another driver, so protocol coordination matters.

## Test/Build Signals
Compile requires the QNAP MCU MFD headers and platform child creation. Runtime tests should probe variants with different drive counts, check LED names, verify off/on/blink command bytes on the MCU bus, and exercise status red/green combinations including mixed blink requests.
