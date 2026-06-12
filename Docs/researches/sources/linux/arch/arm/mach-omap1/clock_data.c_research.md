# Research: sources/linux/arch/arm/mach-omap1/clock_data.c

## Purpose
Concrete OMAP1 clock inventory. It instantiates the `struct omap1_clk` objects for reference, DPLL, ARM, DSP, LCD, UART, USB, and bus clocks, assigning parent relationships, register controls, and rate callbacks for each SoC family.

## Important APIs/Data Structures
- Base clocks such as `ck_ref`, `ck_dpll1`, `arm_ck`, `tc_ck`, `api_ck`, and `lcd_ck_*`.
- SoC-specific UART and USB clock objects (`uart1_1510`, `uart1_16xx`, `usb_hhc_ck16xx`, etc.).
- `arm_idlect1_clk` wrappers used where enabling a clock also affects idle accounting.
- Arrays and lookup data later registered through OMAP1 clock init code.

## Control Flow
- The file mostly defines static data, but the chosen callbacks determine runtime behavior: e.g. CKCTL-based clocks use recalc/set/round helpers, while pure gates use `clkops_generic`.
- DSP clocks are tagged with DSP-domain ops so register access temporarily enables `api_ck`.
- Comments call out clocks that are critical, mis-modeled as simple bits, or expected to be bootloader-enabled.

## Dependencies
- Depends on `clock.h`, `hardware.h`, `iomap.h`, `soc.h`, `usb.h`, and `sram.h`.
- Uses machine-type and CPU-family checks to choose between 1510, 16xx, and 7xx descriptions.

## Integration Points
- Supplies the object graph that `clock.c` manipulates via the common-clock-framework callbacks.
- Some clocks are referenced by string alias or name from board code and peripheral drivers, for example the LCD and UART clock names.

## Risks
- Static clock descriptions are easy to get subtly wrong because parentage, enable register, and rate callback must all agree.
- Several comments mark known modeling debt, especially UART clock mux behavior represented as an `enable_bit`.
- Critical clocks such as `tc2_ck` and `armper_ck` are flagged to stay on, so mistakes here can destabilize the entire platform.

## Test/Build Signals
- Build signals include successful clock registration and correct link-time resolution of all named clock objects.
- Runtime signals include sane `clk_get_rate()` results, working UART/USB/LCD/DSP devices, and absence of idle/gating regressions on specific OMAP1 variants.
