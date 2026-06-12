# Research: sources/linux/drivers/clk/mvebu/cp110-system-controller.c

## Purpose
- Exposes CP110 core clocks and gateable peripheral clocks from the CP110 system controller/syscon block.

## Important APIs/Data Structures
- `cp110_clk_data` is built dynamically as a `clk_hw_onecell_data` with `CP110_MAX_CORE_CLOCKS + CP110_MAX_GATABLE_CLOCKS` entries.
- `struct cp110_gate_clk` implements regmap-backed gate enable/disable/is_enabled operations.
- `cp110_of_clk_get()` multiplexes two-clock-cell OF requests into core-clock or gate-clock namespaces.

## Control Flow
- `cp110_syscon_common_probe()` gets the syscon regmap, reads the NAND clock source selector, registers PLL0 and fixed-factor core clocks, allocates unique names for gate clocks, registers each gate with the appropriate parent, then adds an OF provider.
- Legacy and new bindings share the same core logic through small probe wrappers.

## Dependencies
- Uses syscon/regmap, the common clock framework, the AP/CP unique-name helper, and OF clock-provider APIs.

## Integration Points
- Supports legacy `marvell,cp110-system-controller0` and newer `marvell,cp110-clock` bindings.
- Exports clocks in a two-cell OF namespace where the first cell selects core versus gateable clock type.

## Risks
- Parent assignment for gates is switch-based and name-driven; missing a special case would silently attach the wrong parent.
- Partial failure cleanup is complex and easy to skew if the core-clock list changes.

## Test/Build Signals
- Build signal: two builtin platform drivers cover old and new bindings.
- Runtime signal: regmap read failures and clock-registration failures propagate from probe; PCIe-related gate clocks are marked `CLK_IGNORE_UNUSED` to avoid boot-time link breakage.
