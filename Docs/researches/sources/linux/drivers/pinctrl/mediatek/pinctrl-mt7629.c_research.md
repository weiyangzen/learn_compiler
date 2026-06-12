# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7629.c

## Purpose

This file describes the MT7629 pin controller for the Moore pinctrl framework. It supplies the register layout, pins, mux groups, functions, EINT metadata, and platform-driver glue for `mediatek,mt7629-pinctrl`.

## Important APIs/Data Structures

- `MT7629_PIN()` wraps `MTK_PIN()` with explicit EINT numbers and drive group `DRV_GRP1`.
- `mt7629_pin_*_range[]` arrays define mode, direction, data input, data output, IES, SMT, pull enable, pull select, drive, TDSEL, and RDSEL fields. The I/O configuration ranges are grouped into seven base blocks at offsets `0x1000` through `0x7000` for pin banks.
- `mt7629_reg_cals[]` maps the range arrays to `PINCTRL_PIN_REG_*` IDs.
- `mt7629_pins[]` covers pins 0-78 for Wi-Fi front-end signals, LEDs, watchdog, I2C, UART, Ethernet PHY/MDIO, PCIe, PWM, SPI, and boot flash pins.
- `mt7629_groups[]` contains 42 groups for LEDs, watchdog, I2C, SPI, UART, MDC/MDIO, PCIe, PWM, Wi-Fi, SNFI, and SPI NOR.
- `mt7629_functions[]` exposes 10 logical functions: `eth`, `i2c`, `led`, `pcie`, `pwm`, `spi`, `uart`, `watchdog`, `wifi`, and `flash`.
- `mt7629_eint_hw` uses seven ports, debounce count 16, and `debounce_time_mt2701`.
- `mt7629_data` uses rev1 bias and drive callbacks with `ies_present = true`.

## Control Flow

The driver is registered by `arch_initcall(mt7629_pinctrl_init)`. Probe is straightforward: a matching `mediatek,mt7629-pinctrl` platform device invokes `mt7629_pinctrl_probe()`, which calls `mtk_moore_pinctrl_probe(pdev, &mt7629_data)`. All behavior after that is driven by the common Moore pinctrl implementation and this file's static tables.

## Dependencies

The file includes `pinctrl-moore.h` and depends on common MediaTek pinctrl macros, data structures, debounce timing data, and pinconf callbacks from that framework. It uses `mtk_default_register_base_names`, so the platform device must provide the expected default register resources.

## Integration Points

Board device trees consume this driver by naming the MT7629 compatible and selecting function/group pairs such as `flash` with `snfi` or `spi_nor`, `wifi` with 2G/5G groups, and `pcie` with reset/wake/clock-request groups. GPIO and pinconf integration happens through the `mt7629_data` callback table and register calculators. Interrupt users integrate through `mt7629_eint_hw` and the EINT numbers embedded in `mt7629_pins[]`.

## Risks

The SNFI and SPI NOR groups use the same physical pins with different mux values, so boot-flash configuration is sensitive to the selected function and mode. Several UART and I2C signals have alternate pin locations, making group names part of the ABI for device-tree pin states. The register-bank offsets are regular but still hardware-specific; shifting one bank range can affect many pins. The Wi-Fi front-end arrays are wide and have matching mode arrays, so pin/function array length mismatches would cause incorrect mux programming.

## Test/Build Signals

There are no local tests. Build signals are successful compilation of the static tables against the Moore framework. Runtime signals include platform-driver binding, correct pinmux state selection for flash, Wi-Fi, UART, PCIe, LED, and MDIO groups, GPIO input/output behavior, pull/drive configuration through rev1 helpers, and EINT debounce behavior across the configured seven ports.
