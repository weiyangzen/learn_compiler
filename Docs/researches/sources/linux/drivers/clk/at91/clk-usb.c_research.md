# Research: sources/linux/drivers/clk/at91/clk-usb.c

## Purpose
This file implements the AT91 USB clock family across several hardware generations: sam9x5/sam9x60-style selectable/dividable USB clocks, the sam9n12 enable-gated USB clock, and the older RM9200 USB divider table.

## Important APIs/Data Structures
- `struct at91sam9x5_clk_usb` stores the regmap, saved parent/rate state, USB source mask width, and parent count for modern variants.
- `struct at91rm9200_clk_usb` stores the regmap plus a four-entry divisor table for legacy hardware.
- `at91sam9x5_clk_usb_determine_rate()` and `at91rm9200_clk_usb_determine_rate()` perform parent-assisted rounding for their respective hardware models.
- `_at91sam9x5_clk_register_usb()`, `at91sam9x5_clk_register_usb()`, `sam9x60_clk_register_usb()`, `at91sam9n12_clk_register_usb()`, and `at91rm9200_clk_register_usb()` are the exported constructors.

## Control Flow
- Modern sam9x5/sam9x60 USB clocks read and write `AT91_PMC_USB`, treating the OHCI USB divider as `(div-1)` and the parent selector as either one or two bits depending on `usbs_mask`.
- Their determine-rate path iterates across parents and divisors, asking each parent for a rounded rate and keeping the closest achievable output.
- sam9n12 reuses the same rate logic but adds explicit `enable/disable/is_enabled` control via `AT91_PMC_USBS`, because USB clocking there is tied directly to that gate bit.
- RM9200 uses a static divisor lookup table encoded in `PLLBR`; determine-rate and set-rate search that table instead of linear divisors.
- Save/restore is implemented only for the modern multi-parent clocks, preserving both selected parent and realized rate.

## Dependencies
- Linux common clock framework and AT91 PMC USB/PLLB register definitions.
- SoC setup files that choose the parent arrays and constructor flavor.
- Legacy DT compatibility code that can instantiate each hardware variant from standalone bindings.

## Integration Points
- Provides `usbck`, a parent for host/device system clocks like `uhpck` and `udpck` in multiple SoC setup files.
- Modern variants can request parent-rate changes, so they interact with PLL and main-clock parents through `CLK_SET_RATE_PARENT`.
- The sam9n12 path is tightly coupled to `pllbck`, reflecting that SoC’s special USB clocking model.

## Risks
- The same logical `usbck` concept spans three different hardware models, so using the wrong constructor for a SoC would produce subtly wrong control semantics.
- RM9200 relies on caller-supplied divisor tables; invalid tables compile fine but make rate selection nonsensical.
- Modern determine-rate loops can choose a rounded parent rate above or below the requested exact multiple, so consumer assumptions about exact divisibility can be wrong.

## Test/Build Signals
- Build signal: successful compilation across all exported constructor variants and PMC register definitions.
- Runtime signal: USB clock parent selection and divider programming should show up in `AT91_PMC_USB` or `PLLBR` depending on the hardware family.
- Integration signal: downstream system clocks `uhpck`/`udpck` should derive correctly from `usbck` on each SoC.
- Failure signal: unsupported rates, invalid parent indices, or missing divisor-table matches return `-EINVAL`.
