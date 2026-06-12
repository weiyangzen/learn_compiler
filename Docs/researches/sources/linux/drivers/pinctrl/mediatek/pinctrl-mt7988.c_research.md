# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7988.c

## Purpose

This file describes the MT7988 pin controller for the Moore pinctrl framework. It provides register field maps across multiple IO configuration bases, pin descriptors, a large set of mux groups and functions, EINT metadata, pinconf callbacks, and platform-driver registration for `mediatek,mt7988-pinctrl`.

## Important APIs/Data Structures

- `MT7988_PIN()` wraps `MTK_PIN()` with GPIO mode `0`, EINT number equal to the pin number, and drive group `DRV_GRP4`.
- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` encode field ranges with explicit base indexes. `mt7988_pinctrl_register_base_names[]` names the bases as `gpio`, `iocfg_tr`, `iocfg_br`, `iocfg_rb`, `iocfg_lb`, and `iocfg_tl`.
- `mt7988_pin_*_range[]` arrays define mode, direction, input, output, IES, SMT, PU, PD, drive, PUPD, R0, and R1 fields.
- `mt7988_reg_cals[]` maps those field arrays to the Moore register IDs.
- `mt7988_pins[]` describes pins 0-83. `mt7988_groups[]` contains 122 mux groups covering UART, TOPS/JTAG, USXGMII, DFD, multiple I2C buses and PHY-management buses, MDIO, PCIe wake/clock/reset/I2C, PMIC, watchdog, SPI, SNFI, UDI, eMMC, SD card, audio, PWM, LEDs, USB VBUS, and Ethernet.
- `mt7988_functions[]` exposes 16 functions: audio, jtag, int_usxgmii, pwm, dfd, i2c, eth, pcie, pmic, watchdog, spi, flash, uart, udi, usb, and led.
- `mt7988_data` enables basic bias callbacks, combo bias callbacks, `mt7988_pull_type`, advanced pulls, and rev1 drive callbacks.

## Control Flow

`arch_initcall(mt7988_pinctrl_init)` registers the platform driver. A `mediatek,mt7988-pinctrl` match invokes `mt7988_pinctrl_probe()`, which calls `mtk_moore_pinctrl_probe(pdev, &mt7988_data)`. The common Moore code then uses this file's tables for pinmux, GPIO, pinconf, and EINT handling.

## Dependencies

The file includes `pinctrl-moore.h` and relies on Moore framework macros and helper callbacks. Because most electrical configuration fields use `PIN_FIELD_BASE()`, the platform device must expose register resources matching `mt7988_pinctrl_register_base_names[]`.

## Integration Points

Device-tree integration is through the MT7988 compatible plus function/group selections. The file exposes many board-facing alternatives for high-speed networking, PCIe, flash, USB, LEDs, and management I2C buses, so it is a central routing contract for MT7988 board descriptions. EINT integration uses seven ports and debounce count 16. Pinconf integration uses both classic PU/PD fields and advanced pull fields selected through `mt7988_pull_type`.

## Risks

The large group table has several repeated or similarly named alternatives, especially around UART, TOPS, PCIe, I2C, and LED routing. A typo in a group name can become a device-tree ABI issue, while a wrong pin or mux value can break a peripheral without compile-time detection. Multi-base register fields are sensitive to base-index errors. Pull configuration spans PU/PD and PUPD/R0/R1 tables, so `mt7988_pull_type` must stay aligned with the electrical tables. High-speed interfaces such as USXGMII, PCIe, and Ethernet MDIO are particularly sensitive to mux and drive settings.

## Test/Build Signals

There are no local tests. Build signals are successful compilation against the Moore framework and resolution of all table symbols. Runtime validation should include platform-driver binding, register-base mapping, mux application for representative Ethernet/USXGMII/PCIe/flash/UART/SPI/I2C/USB/LED groups, GPIO I/O, EINT behavior, and pinconf checks for drive strength and advanced pull settings.
