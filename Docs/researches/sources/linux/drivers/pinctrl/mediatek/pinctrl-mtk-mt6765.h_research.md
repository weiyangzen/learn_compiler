# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6765.h

## Purpose

This header defines the MT6765 pin descriptor inventory for the MediaTek Paris pinctrl framework. It provides `mtk_pins_mt6765[]`, a 180-entry `struct mtk_pin_desc` table for GPIO pins 0 through 179.

The descriptor set covers mobile SoC functions including UART, clock monitor outputs, modem interrupts, I2S audio, SPI and SCP SPI, PWM, touch-panel always-on GPIO aliases, antenna selection, connectivity debug, MSDC storage, keypad, JTAG, I2C, baseband BPI signals, and reserved/simple GPIO-only tail pins.

## Important APIs and Data Structures

- `static struct mtk_pin_desc mtk_pins_mt6765[]`: the MT6765 Paris-style pin descriptor array. This file does not mark the array `const`.
- `MTK_PIN(number, name, eint, drv_grp, functions...)`: creates each descriptor with pin id, name, EINT mapping, drive-strength group, and mux functions.
- `MTK_EINT_FUNCTION(port, eint)`: encodes interrupt mapping. Most early pins map directly to EINT numbers; the tail region contains many `MTK_EINT_FUNCTION(0, NO_EINT_SUPPORT)` entries.
- `DRV_GRP0` and `DRV_GRP4`: drive-strength group identifiers used by the Paris pin configuration layer. This file overwhelmingly uses `DRV_GRP4`, with a small group of `DRV_GRP0` pins.
- `MTK_FUNCTION(selector, name)`: defines each alternate mux selector. Selector `0` is the GPIO name for every pin.

## Control Flow

There is no procedural control flow. The header contributes static initializer data after macro expansion. Runtime behavior is driven by consumers that include the table and use the Paris pinctrl core to translate pin ids and mux selectors into register programming.

The table is sorted numerically. Early pins expose dense alternate-function sets, while the final GPIO-only region from the mid-160s to 178 mostly preserves pin numbering and drive/EINT metadata without additional mux functions.

## Dependencies

- `"pinctrl-paris.h"` supplies `struct mtk_pin_desc`, `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, `DRV_GRP0`, `DRV_GRP4`, and `NO_EINT_SUPPORT`.

No other files were researched for this report.

## Integration Points

`mtk_pins_mt6765[]` is intended to be attached to MT6765 SoC pinctrl metadata. Function labels such as `"UTXD1"`, `"URXD1"`, `"SPI1_B_MI"`, `"SCP_SPI1_MI"`, `"MSDC0_DAT*"`, `"KPCOL*"`, `"KPROW*"`, `"SDA*"`, `"SCL*"`, `"BPI_BUS*"`, `"CONN_*"`, and `"DBG_MON_*"` are the names that higher-level pinmux descriptions must match through the MediaTek group/function mapping code.

Electrical configuration integration is explicit through drive groups. Most pins use `DRV_GRP4`; a small subset uses `DRV_GRP0`, so drive-strength register calculations depend on the table as well as mux selection.

EINT integration is partial. The table contains 180 pins and 66 entries with `NO_EINT_SUPPORT`, concentrated in ranges where the pin remains GPIO-addressable but cannot generate an external interrupt.

## Risks

- The array is non-`const`, unlike several neighboring Paris-style headers. If a consumer expects read-only descriptor data, this difference is worth preserving or reviewing deliberately.
- Sparse selector values appear frequently, for example entries that skip selector numbers. Filling gaps or compacting selectors would change hardware mux encoding.
- Tail pins with only GPIO functions and `NO_EINT_SUPPORT` still preserve real pin numbers. Removing them would shift table size and break pin id references.
- Multiple subsystems share pins: modem, connectivity, touch-panel always-on, audio, storage, and debug. Incorrect labels or selectors can cause cross-subsystem failures.
- Drive group mistakes are not visible from function names but can affect signal integrity.

## Test and Build Signals

- The header has a valid include guard, SPDX tag, and one `pinctrl-paris.h` dependency.
- Static signals: 180 `MTK_PIN` entries, pin ids 0 through 179, 175 visible `DRV_GRP4` entries and 5 `DRV_GRP0` entries, plus 66 EINT mappings with `NO_EINT_SUPPORT`.
- Compilation of a consumer validates the Paris macro initializer shape and the non-const table declaration.
- Runtime/build validation should include kernel pinctrl registration, device-tree mux selection for common MT6765 peripherals, GPIO request tests, EINT tests on interrupt-capable pins, and drive-strength configuration checks where board signal quality matters.
