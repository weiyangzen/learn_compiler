# Research: sources/linux/include/linux/gpio/gpio-nomadik.h

## Purpose
This header shares Nomadik/ST-Ericsson GPIO and pinctrl definitions between the Nomadik GPIO driver and pinctrl driver.

## Important APIs/Data Structures
It defines Nomadik GPIO bank sizing, register offsets, pull and sleep-mode enums, alternate-function constants, and `struct nmk_gpio_chip` with the embedded `gpio_chip`, MMIO base, clock, bank number, lock, sleep state, interrupt masks, wake masks, pull-up and low-EMI state. Pinctrl data structures include `prcm_gpiocr_altcx`, `nmk_function`, `nmk_pingroup`, and `nmk_pinctrl_soc_data`.

## Control Flow
Per-SoC init functions populate an `nmk_pinctrl_soc_data` pointer when their Kconfig option is enabled; otherwise inline stubs do nothing. GPIO and pinctrl code share helpers for debug display, output programming, sleep-mode programming, and chip population from firmware nodes.

## Dependencies
The header relies on GPIO, pinctrl pin/group descriptors, clocks, platform devices, firmware nodes, spinlocks, debugfs `seq_file`, and Kconfig options for STN8815, DB8500, DB8540, DEBUG_FS, and PINCTRL_NOMADIK.

## Integration Points
Nomadik pinctrl uses the GPIO chip array and sleep-mode lock, while the GPIO driver calls pinctrl-side PRCM GPIOCR mode helpers. Firmware/platform probing enters through `nmk_gpio_populate_chip()`.

## Risks
The header exposes shared global state when `CONFIG_PINCTRL_NOMADIK` is enabled, so GPIO/pinctrl ordering and locking are important. Register offsets and alternate-function encoding are SoC-specific and easy to misapply across variants.

## Test/Build Signals
Build signals include each Nomadik SoC Kconfig combination and debugfs on/off. Runtime signals include correct bank creation, alternate-function selection, wake mask preservation, debugfs GPIO state output, and suspend sleep-mode handling.
