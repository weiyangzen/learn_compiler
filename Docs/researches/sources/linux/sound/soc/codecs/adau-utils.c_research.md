# Research: sources/linux/sound/soc/codecs/adau-utils.c

## Purpose
This file implements a shared ADAU-family helper for calculating PLL register bytes from input and output frequencies. It is used by codecs that need to program Analog Devices fractional/integer PLL blocks.

## Important APIs/data structures
The only public API is `adau_calc_pll_cfg(unsigned int freq_in, unsigned int freq_out, uint8_t regs[5])`, exported with `EXPORT_SYMBOL_GPL`. It fills five register bytes encoding denominator `m`, numerator `n`, integer multiplier `r`, divider `div`, and fractional-mode enable.

## Control flow
If `freq_out` is zero, all PLL fields are cleared. Otherwise, the function checks whether `freq_out` is an integer multiple of `freq_in`. For fractional cases, it divides the input down using `DIV_ROUND_UP(freq_in, 13500000)`, computes integer and fractional components, reduces the fraction with `gcd()`, and adjusts the divider encoding. It rejects values outside hardware ranges (`n`/`m` 16-bit, `div <= 3`, `2 <= r <= 8`). Finally it writes big-endian `m` and `n` bytes and the packed control byte into `regs`.

## Dependencies
Dependencies are `<linux/gcd.h>`, kernel math helpers, module infrastructure, and the prototype in `adau-utils.h`.

## Integration points
`adau1372.c` calls this helper to generate PLL bytes for a 49.152 MHz internal target when MCLK is not directly usable. `adau1373.c` calls it when configuring PLL1/PLL2 through the component `.set_pll` callback. Other ADAU codec drivers can share the same exported helper.

## Risks
The helper assumes nonzero `freq_in` whenever `freq_out` is nonzero; callers must validate input clocks. Fractional calculation changes `freq_in` locally after choosing a divider, so review against the target PLL data sheet is needed before reusing it for unrelated hardware. It returns `-EINVAL` on out-of-range ratios, and callers may collapse that error into generic invalid-configuration paths.

## Test/build signals
Build with ADAU codec users and verify symbol export. Unit-style validation should compare known input/output pairs against expected five-byte PLL sequences, including integer mode, fractional mode, zero-output disable, too-low/high ratios, and divider boundary cases. Runtime signals are successful PLL lock in `adau1372` and valid PLL programming in `adau1373`.
