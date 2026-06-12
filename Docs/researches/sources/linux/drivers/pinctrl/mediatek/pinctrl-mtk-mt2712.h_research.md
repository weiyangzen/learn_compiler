# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt2712.h

## Purpose

This header defines the MT2712 pin inventory for the MediaTek pinctrl driver family. Its single exported artifact inside the translation unit is the static `mtk_pins_mt2712[]` table, containing 210 `struct mtk_desc_pin` entries for pins 0 through 209. Each entry binds a Linux pin number and name to the `"mt2712"` SoC label, optional external interrupt metadata, and the mux function names available at each function selector.

The table covers a broad MT2712 I/O surface: EINT/PWM/keypad pins at the low end, storage interfaces such as NAND/NOR/MSDC, Ethernet pins, UART/I2C/SPI groups, JTAG, audio I2S/TDM/PCM/MRG functions, and PCIe sideband pins at the end.

## Important APIs and Data Structures

- `static const struct mtk_desc_pin mtk_pins_mt2712[]`: the complete pin descriptor array for MT2712.
- `MTK_PIN(...)`: wraps one physical pin descriptor.
- `PINCTRL_PIN(number, name)`: supplies the Linux pinctrl pin id/name pair used by generic pinctrl APIs.
- `MTK_EINT_FUNCTION(port, eint)`: records the EINT controller mapping, using `NO_EINT_SUPPORT` where no external interrupt line exists.
- `MTK_FUNCTION(selector, name)`: enumerates mux selector values and their function labels. Selector `0` is consistently the GPIO function.

The table uses the older `struct mtk_desc_pin` style from `pinctrl-mtk-common.h`, not the Paris `struct mtk_pin_desc` style. It therefore stores package ball data as the second macro argument, which is `NULL` throughout this file, plus the literal SoC string `"mt2712"`.

## Control Flow

There is no runtime control flow in this header. At compile time, the preprocessor expands each `MTK_PIN`, `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` macro into initializer data for `mtk_pins_mt2712[]`. At runtime, the driver code that includes this header can pass the array to the MediaTek pinctrl core, which then uses the descriptors to answer pin enumeration, GPIO mux, and EINT mapping requests.

The data is ordered by numeric pin id. This ordering matters because many pinctrl users and debug paths expect table indices, pin ids, and device-tree pin references to remain aligned.

## Dependencies

- `<linux/pinctrl/pinctrl.h>` provides `PINCTRL_PIN` and generic pinctrl types.
- `"pinctrl-mtk-common.h"` provides `struct mtk_desc_pin` and the MediaTek descriptor macros used in this older table format.
- Macro constants such as `NO_EINT_SUPPORT` must be available from the MediaTek common header path.

No other local files were researched for this report.

## Integration Points

The integration point is the `mtk_pins_mt2712[]` descriptor table. A corresponding MT2712 pinctrl driver source can include this header and attach the table to the SoC's pin controller metadata. The string function names such as `"MSDC0E_CLK"`, `"GBE_TXD3"`, `"I2C_SDA0"`, `"SPI0_CSN"`, `"I2SI0_DATA"`, and `"TDMO0_MCLK"` are the names exposed to pinmux consumers through MediaTek pin function/group mapping logic.

External interrupt integration is embedded per pin. Most pins have concrete EINT numbers, while the MSDC0E block around pins 37 through 47 has explicit `NO_EINT_SUPPORT`, indicating that not all mux-capable pins can be used as interrupt inputs.

## Risks

- The table is large and purely positional. Off-by-one edits or reordered entries could silently bind a function list to the wrong pin id.
- Function selector values are sparse in places. Consumers rely on the numeric selector, not just the label, so renumbering a `MTK_FUNCTION` entry is a hardware behavior change.
- Many pins expose multiple high-impact alternate functions, including debug, boot/storage, Ethernet, audio, and PCIe sideband signals. Incorrect mux data can break early board bring-up even if the header compiles.
- Package ball metadata is `NULL` for all entries. Any tooling expecting ball names from this older descriptor format cannot derive them from this file.
- `NO_EINT_SUPPORT` entries must stay aligned with the hardware interrupt matrix; adding a GPIO-capable mux name does not imply EINT capability.

## Test and Build Signals

- The header has a conventional include guard and SPDX tag.
- A compile check of a consumer translation unit would validate macro availability, `struct mtk_desc_pin` layout compatibility, and initializer arity.
- Static review signals: 210 `MTK_PIN` entries, first pin `PINCTRL_PIN(0, "EINT0")`, last pin `PINCTRL_PIN(209, "WAKEEN_P1")`, and 11 EINT entries using `NO_EINT_SUPPORT`.
- There are no functions or local unit-test hooks in this file; validation is mainly kernel build coverage plus board-level pinmux, GPIO, and interrupt tests on MT2712 hardware.
