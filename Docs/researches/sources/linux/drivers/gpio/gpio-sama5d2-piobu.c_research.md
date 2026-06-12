# Research: sources/linux/drivers/gpio/gpio-sama5d2-piobu.c

## Purpose
`gpio-sama5d2-piobu.c` exposes the SAMA5D2 SECUMOD PIOBU pins as an 8-line GPIO controller. It also disables tamper detection and tamper wakeup use for each pin so the pins can be safely used as GPIOs.

## Important APIs/data structures
`struct sama5d2_piobu` stores the `gpio_chip` and a syscon regmap. The register model uses per-pin PIOBU registers starting at `PIOBU_BASE`, plus BMPR, NMPR, and WKPR protection/wakeup registers. GPIO operations are implemented through `sama5d2_piobu_read_value()` and `sama5d2_piobu_write_value()`.

## Control flow
Probe allocates state, fills an 8-line gpiochip, obtains the regmap from the device node with `syscon_node_to_regmap()`, registers the gpiochip, and then calls `sama5d2_piobu_setup_pin()` for each pin. Setup clears the tamper-detection and wakeup bits in BMPR, NMPR, and WKPR. Direction input clears the OUTPUT bit in the pin register. Direction output writes the OUTPUT bit and the selected SOD value together. Get first reads direction, then reads either PDS for input or SOD for output. Set updates the SOD bit.

## Dependencies
The driver depends on platform-device probing, OF matching, syscon/regmap access, gpiolib, and bit helpers. The gpiochip marks `can_sleep = 0`, although regmap access may still be backed by the syscon implementation.

## Integration points
The OF compatible is `atmel,sama5d2-secumod`. The GPIO provider is tied to the SECUMOD syscon node rather than a standalone MMIO mapping. It has no IRQ support.

## Risks
Register bit naming is slightly confusing because the datasheet calls the direction bit `OUTPUT`; the code maps it to gpiolib directions. Probe registers the gpiochip before per-pin tamper/wakeup setup, so setup failure after registration aborts probe but occurs after the chip was added through devm cleanup. Consumers expecting tamper functionality must not share these pins after this driver clears protection/wakeup bits.

## Test/build signals
Build tests should cover syscon and regmap dependencies. Runtime checks include successful syscon lookup, 8-line registration, direction input/output behavior, get reading PDS versus SOD depending on direction, set updating SOD, and all BMPR/NMPR/WKPR bits being cleared for GPIO-owned pins.
