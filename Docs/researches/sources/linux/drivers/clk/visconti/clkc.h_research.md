# Research: sources/linux/drivers/clk/visconti/clkc.h

## Purpose
This header defines the generic Visconti clock-provider, gate-descriptor, and fixed-clock descriptor types used by the clock controller implementation.

## Important APIs/Data Structures
- `struct visconti_clk_provider` holds the device, regmap, and one-cell `clk_hw` array.
- `struct visconti_clk_gate_table` is the SoC description record for a gate clock, including ID, parent data, gate register offsets, divider, and reset ID.
- `struct visconti_fixed_clk` describes fixed-factor clock entries.
- `struct visconti_clk_gate` is the runtime gate object.
- Declares `visconti_init_clk()` and `visconti_clk_register_gates()`.
- `NO_RESET` marks clocks without an associated reset line.

## Control Flow
- SoC-specific code populates descriptor tables with these structures, then passes them to the registration helpers.

## Dependencies
- Depends on syscon/regmap, OF, common clock framework, and the local reset descriptor header.

## Integration Points
- Shared by `clkc.c` and `clkc-tmpv770x.c`.
- Encodes the data contract between SoC-specific tables and the generic gate-registration logic.

## Risks
- The same structure carries both gate and divisor metadata, so invalid combinations are possible if tables are wrong.
- `flags` fields are plain integers; there is no local validation that only clock-framework flags are used.

## Test/Build Signals
- No direct tests.
- Build success depends on matching structure layouts expected by `clkc.c`.
