# Research: sources/linux/arch/mips/alchemy/common/gpiolib.c

## Purpose
This file connects Alchemy GPIO hardware to Linux gpiolib. It exposes the older split `GPIO1`/`GPIO2` blocks on early Au1xxx parts and the unified GPIC-style GPIO block on Au1300.

## Important APIs/Data Structures
The important data structures are `alchemy_gpio_chip[]` for the legacy blocks and `au1300_gpiochip` for Au1300.
Each chip provides `direction_input`, `direction_output`, `get`, `set`, and `to_irq` hooks implemented as thin wrappers around Alchemy-specific GPIO helpers.
The registration entry point is `alchemy_gpiochip_init()` at `arch_initcall` level.

## Control Flow
The wrapper functions translate chip-local offsets into Alchemy global GPIO numbers and then delegate to the SoC-specific helpers. `alchemy_gpiochip_init()` chooses which chip set to register by `alchemy_get_cputype()`: one block on Au1000, two blocks on Au1500 through Au1200, or the GPIC-backed block on Au1300.

## Dependencies
It depends on `GPIOLIB`, `gpio-au1000.h`, `gpio-au1300.h`, and correct SoC type detection.

## Integration Points
Board files rely on the chip labels defined here, especially `alchemy-gpio1`, `alchemy-gpio2`, and `alchemy-gpic`. For example, the MTX-1 and GPR board files bind software-node or lookup-table GPIO references against these labels.

## Risks
The code only handles registration, not teardown, which is fine for built-in platform code but means labels and numbering are effectively ABI. The CPU-range switch `ALCHEMY_CPU_AU1500...ALCHEMY_CPU_AU1200` also assumes the enum ordering remains stable.

## Test/Build Signals
Runtime validation is straightforward: the expected GPIO chips should appear with the labels defined here, and board files using `alchemy-gpio2` should resolve their GPIO references successfully.
