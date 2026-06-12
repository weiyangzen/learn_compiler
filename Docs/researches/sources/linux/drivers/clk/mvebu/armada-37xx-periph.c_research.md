# Research: sources/linux/drivers/clk/mvebu/armada-37xx-periph.c

## Purpose
- Implements the Armada 37xx northbridge and southbridge peripheral clock controllers as composite clocks built from muxes, dividers, gates, and DVFS-aware CPU-clock logic.

## Important APIs/Data Structures
- `struct clk_periph_driver_data` stores provider state, lock, MMIO base, and suspend/resume register snapshots.
- `struct clk_periph_data` describes one exported composite clock and which sub-blocks it uses.
- `struct clk_double_div` and `struct clk_pm_cpu` implement custom rate logic for cascaded dividers and DVFS-aware CPU clocks.
- Large macro-generated tables (`data_nb[]`, `data_sb[]`) define the exported clock graph.

## Control Flow
- Probe selects the northbridge or southbridge descriptor set from OF match data, allocates onecell storage, maps registers, then registers each composite clock with `clk_hw_register_composite()`.
- `clk_pm_cpu_*` functions switch behavior based on whether northbridge DVFS is enabled via syscon/regmap.
- The workaround path `clk_pm_cpu_set_rate_wa()` forces an intermediate L1 step and 20 ms delay when ramping to >=1 GHz from low load levels.
- Suspend saves all controller registers; resume restores them in the documented firmware order.

## Dependencies
- Uses the common clock framework, syscon/regmap, platform PM hooks, and OF matching.

## Integration Points
- Bound to `marvell,armada-3700-periph-clock-nb` and `marvell,armada-3700-periph-clock-sb`.
- Relies on parent clocks named `TBG-A-P`, `TBG-B-P`, `TBG-A-S`, `TBG-B-S`, and `xtal`, which are provided by sibling drivers.

## Risks
- The file is highly macro- and descriptor-driven; subtle register-offset or parent-name mistakes would be difficult to spot.
- DVFS-aware CPU rate changes silently refuse operation with `-EINVAL` when the PM syscon is absent or DVFS is disabled.

## Test/Build Signals
- Build signal: builtin platform driver with system-sleep PM ops.
- Runtime signal: failed composite registrations log the clock name; suspend/resume support indicates this driver is expected to survive deep power transitions.
