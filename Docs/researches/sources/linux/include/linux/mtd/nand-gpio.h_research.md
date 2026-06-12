# Research: sources/linux/include/linux/mtd/nand-gpio.h

## Purpose
Defines platform data for bit-banged GPIO NAND devices.

## Important APIs/data structures
`struct gpio_nand_platdata` stores the embedded `platform_nand_data`, GPIO pin numbers for ALE/CLE/NCE/RB, chip-delay timing, and optional `gpio_chip` name.

Local declaration scan: 1 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `gpio_nand_platdata`, `mtd_partition`.

## Control flow
Platform code supplies GPIO assignments; the GPIO NAND driver toggles CLE/ALE/NCE and samples ready/busy through these fields while using platform NAND chip/control metadata.

## Dependencies
Includes `linux/mtd/platnand.h` for `struct platform_nand_data`. Direct include scan: `<linux/mtd/rawnand.h>`.

## Integration points
Bridges legacy platform descriptions to raw NAND support where NAND control lines are exposed as GPIOs rather than a dedicated controller.

## Risks
GPIO polarity, ready/busy availability, and chip-delay values are board-specific. Incorrect pins can issue destructive NAND commands to the wrong line state.

## Test/build signals
Build signals are GPIO NAND and platform NAND compilation. Runtime signals include successful chip ID read, ready/busy waits, and stable page read/write tests.
