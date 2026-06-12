# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7981.c

## Purpose

This file describes the MT7981 pin controller for the Moore pinctrl framework. It maps MT7981 pins to register fields spread across multiple IO configuration bases, exposes pin groups and device-tree functions, and registers the `mediatek,mt7981-pinctrl` platform driver.

## Important APIs/Data Structures

- `MT7981_PIN()` wraps `MTK_PIN()` with GPIO mode `0`, EINT number equal to the pin number, and drive group `DRV_GRP4`.
- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` extend field descriptions with an explicit register-base index, allowing per-pin fields to live in `gpio`, `iocfg_rt`, `iocfg_rm`, `iocfg_rb`, `iocfg_lb`, `iocfg_bl`, `iocfg_tm`, or `iocfg_tl`.
- `mt7981_pin_*_range[]` arrays describe mode, direction, input, output, IES, SMT, PU, PD, drive, PUPD, R0, and R1 register fields.
- `mt7981_reg_cals[]` maps those ranges to Moore register IDs.
- `mt7981_pins[]` lists pins 0-56, and `mt7981_groups[]` contains 71 mux groups for debug/AICE, UART, DFD, watchdog, PCIe, JTAG, LEDs, PTA, PWM, SPI, I2C, PCM, UDI, USB VBUS, eMMC/SNFI flash, Ethernet, and antenna selection.
- `mt7981_functions[]` exposes 17 logical functions, including `wa_aice`, `uart`, `dfd`, `watchdog`, `pcie`, `jtag`, `led`, `pta`, `pwm`, `spi`, `i2c`, `pcm`, `udi`, `usb`, `flash`, `eth`, and `ant`.
- `mt7981_data` enables combo bias handling, advanced pulls, rev1 drive helpers, and `mt7981_pull_type`.

## Control Flow

`arch_initcall(mt7981_pinctrl_init)` registers the platform driver. Probe for `mediatek,mt7981-pinctrl` calls `mt7981_pinctrl_probe()`, which delegates to `mtk_moore_pinctrl_probe(pdev, &mt7981_data)`. The common driver then serves pinctrl, GPIO, pinconf, and EINT requests from this static SoC data.

## Dependencies

The file includes `pinctrl-moore.h`. It depends on Moore macros and helper callbacks, plus the register-base names declared in `mt7981_pinctrl_register_base_names[]`. The platform device must supply resources matching those base names for `PIN_FIELD_BASE()` entries to resolve correctly.

## Integration Points

Device trees use the MT7981 compatible and select one of the exposed function/group combinations. GPIO and EINT integration use `gpio_m = 0`, `ies_present = true`, and `mt7981_eint_hw` with seven ports and debounce count 16. Pin configuration uses simple bias callbacks, combo bias callbacks, advanced pull callbacks, pull-type metadata, and rev1 drive callbacks.

## Risks

Multi-base register addressing is the main maintenance risk: each `PIN_FIELD_BASE()` entry must match both a base index and bit position. Pull configuration is split across PU/PD and PUPD/R0/R1 mechanisms, so `mt7981_pull_type` must remain consistent with the register tables. Several groups share pins across debug, UART, JTAG, PWM, SPI, and LED roles; device-tree group names therefore carry hardware routing semantics.

## Test/Build Signals

There are no in-file tests. Build validation should compile the Moore framework and verify all table references in `mt7981_data` resolve. Runtime signals include successful platform-driver binding, correct mapping of all named register bases, mux selection for flash/Ethernet/PCIe/UART/SPI/I2C groups, GPIO I/O, EINT operation, and pinconf validation for both basic and advanced pull modes.
