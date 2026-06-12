# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mult.h

## Purpose
This header defines the multiplier-only clock class metadata and macro constructors used by SUNXI CCU PLL-style clocks.

## Important APIs/Data Structures
- `struct ccu_mult_internal` describes a multiplier field with shift, width, offset, min, and max.
- `struct ccu_mult` contains an enable bit, lock bit, multiplier metadata, fractional metadata, mux metadata, and `struct ccu_common`.
- Helper initializer macros such as `_SUNXI_CCU_MULT` and `SUNXI_CCU_N_WITH_GATE_LOCK` create multiplier-based clock objects.
- `hw_to_ccu_mult()` downcasts from `clk_hw`.

## Control Flow
- No runtime flow is implemented here.
- Macro initializers decide the register field bounds and which `clk_ops` are attached in the instantiated objects.

## Dependencies
- Local `ccu_common.h`, `ccu_frac.h`, and `ccu_mux.h`.

## Integration Points
- Used by SoC-specific CCU files and consumed operationally by `ccu_mult.c`.
- Shares concepts with NM/NK/NKMP classes that combine multiplier metadata with additional divider fields.

## Risks
- The compact macro surface can hide min/max or offset assumptions that materially affect PLL rate search.

## Test/Build Signals
- Build signal is successful macro use in SoC CCU implementations.
- Runtime signal is indirect through correct `ccu_mult.c` behavior on instantiated clocks.
