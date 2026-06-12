# Research: sources/linux/drivers/clk/sophgo/Kconfig

## Purpose
Defines the build-time configuration menu for Sophgo clock-controller drivers, covering CV1800-series, SG2042 PLL/clock-generator/RP-gate blocks, and SG2044 PLL/common clock support.

## Important APIs/Data Structures
- Kconfig symbols:
  - `CLK_SOPHGO_CV1800`
  - `CLK_SOPHGO_SG2042_PLL`
  - `CLK_SOPHGO_SG2042_CLKGEN`
  - `CLK_SOPHGO_SG2042_RPGATE`
  - `CLK_SOPHGO_SG2044`
  - `CLK_SOPHGO_SG2044_PLL`
- Dependency relationships and helper selections such as `ARCH_SOPHGO`, `COMPILE_TEST`, `MFD_SYSCON`, and `REGMAP_MMIO`.

## Control Flow
The file participates in configuration-time rather than runtime control flow. Selecting a symbol decides whether the corresponding object file is compiled and whether prerequisite subsystems are enabled. The SG2042 path is intentionally staged: PLL support gates CLKGEN, and CLKGEN gates RPGATE.

## Dependencies
- Architecture or compile-test visibility through `ARCH_SOPHGO || COMPILE_TEST`.
- `CLK_SOPHGO_SG2042_CLKGEN` depends on `CLK_SOPHGO_SG2042_PLL`.
- `CLK_SOPHGO_SG2042_RPGATE` depends on `CLK_SOPHGO_SG2042_CLKGEN`.
- `CLK_SOPHGO_SG2044_PLL` selects syscon/regmap helpers.

## Integration Points
- Feeds the corresponding `Makefile` object selections.
- Documents expected parent-clock topology in help text, for example SG2042 CLKGEN depending on PLL clocks.

## Risks
- The SG2042 dependency chain is strict; incorrect symbol selection can compile only part of the clock stack and leave DT nodes without providers.
- Help text is the only place some hardware assumptions are stated, such as the required 25 MHz oscillator.

## Test/Build Signals
- Primary build signal: Kconfig dependencies and `select` statements.
- `COMPILE_TEST` support provides non-native build coverage.
- No runtime tests are defined here.
