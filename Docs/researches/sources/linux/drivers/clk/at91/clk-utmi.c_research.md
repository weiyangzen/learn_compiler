# Research: sources/linux/drivers/clk/at91/clk-utmi.c

## Purpose
This file implements UTMI reference clocks for AT91 platforms. It handles both the older 480 MHz UPLL-backed UTMI clock path and the newer SAMA7G5 XTAL-frequency-programmed UTMI path.

## Important APIs/Data Structures
- `struct clk_utmi` stores the PMC regmap, optional SFR regmap, and saved enable state.
- `UTMI_RATE` encodes the fixed 480 MHz output exported by both hardware variants.
- `clk_utmi_prepare()` configures reference-frequency trimming, enables UPLL/bias circuitry, and polls for `LOCKU`.
- `clk_utmi_sama7g5_prepare()` programs `AT91_PMC_XTALF` directly for a limited set of crystal frequencies.
- `at91_clk_register_utmi()` and `at91_clk_sama7g5_register_utmi()` are the public constructors built on the shared internal helper.

## Control Flow
- The older prepare path reads the parent main-clock rate, maps it to a supported UTMI trim code, optionally updates the SFR trim register, enables UPLL/bias bits in `UCKR`, and waits for the UTMI lock bit.
- Unprepare clears `UPLLEN`; recalc always reports the fixed 480 MHz output.
- Save/restore simply remembers whether the UTMI clock was prepared and replays the prepare step if needed.
- The SAMA7G5 variant does not enable a PLL directly; it writes a crystal-frequency code into `XTALF`, considers the configuration “prepared” when that code matches the parent rate, and reuses the same fixed 480 MHz recalc logic.
- The shared internal registration helper supports either a named parent or a `parent_hw`, allowing use in both early setup and DT-compat contexts.

## Dependencies
- Linux common clock framework, regmap, and AT91 PMC/SFR register definitions.
- Optional SFR syscon mapping for older UTMI trim programming.
- SoC setup files that supply the correct parent (`mainck` or `main_osc`) and choose the older or newer registration entry point.

## Integration Points
- Older SoC setup files register `utmick` as a core clock used by USB and master/system domains.
- SAMA7G5-class code can use the specialized constructor that validates against a different supported set of crystal frequencies.
- The legacy DT compatibility layer can also instantiate the older UTMI object from standalone nodes.

## Risks
- Supported parent frequencies are hard-coded; unsupported board crystals fail with `-EINVAL` and prevent UTMI-dependent clocks from coming up.
- Older hardware may require the SFR regmap for non-12 MHz reference clocks; if it is absent, initialization fails even if the PMC regmap exists.
- The older prepare path busy-waits for lock without a timeout, so hardware that never locks can stall clock enable.

## Test/Build Signals
- Build signal: successful compile against UTMI/UCKR and SFR trim definitions.
- Runtime signal: prepare should either assert `LOCKU` on older hardware or program the correct `XTALF` code on SAMA7G5 hardware, while `recalc_rate()` always reports 480 MHz.
- Integration signal: USB and master-tree users depending on `utmick` should resolve and enable successfully once the parent crystal rate is valid.
- Failure signal: unsupported parent frequencies produce explicit error messages and `-EINVAL`.
