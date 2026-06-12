# Research: sources/linux/drivers/clk/mvebu/ap-cpu-clk.c

## Purpose
- Implements the Armada AP806/AP807 CPU cluster clock controller, allowing rate readback and divider-based DFS changes per CPU cluster.

## Important APIs/Data Structures
- `struct cpu_dfs_regs` abstracts the DFS register layout differences between AP806 and AP807.
- `struct ap_cpu_clk` stores cluster index, regmap, register-layout descriptor, and registered `clk_hw`.
- `ap_cpu_clk_recalc_rate()`, `ap_cpu_clk_determine_rate()`, and `ap_cpu_clk_set_rate()` provide the cluster clock operations.

## Control Flow
- Probe obtains the parent syscon regmap, determines how many CPU clusters exist by scanning CPU nodes and hardware IDs, allocates one `ap_cpu_clk` per present cluster, and registers a onecell provider.
- `set_rate` rewrites the divider field, forces reload, asserts the ratio-change request bit, then polls the ratio-stable status bit through regmap polling.
- AP807 handling programs a second divider channel with a fixed 1:3 relationship.

## Dependencies
- Uses the common clock framework, OF CPU enumeration, syscon/regmap, and the unique-name helper from `armada_ap_cp_helper.h`.

## Integration Points
- Bound to `marvell,ap806-cpu-clock` and `marvell,ap807-cpu-clock`.
- Parent clocks come from cluster-indexed input clocks provided by the AP system-controller clock driver.

## Risks
- Cluster enumeration depends on CPU hardware IDs matching the expected APN806 cluster bit layout.
- The code mutates the string literal template `\"cpu-cluster-0\"` by offsetting `clk_name[12]`, which works only because it points to mutable storage in practice would be unsafe if treated as immutable string literal data.

## Test/Build Signals
- Build signal: builtin platform driver with OF match data selecting AP806 vs AP807 register layouts.
- Runtime signal: regmap poll timeout propagates out of `set_rate`, which is the key DFS failure path.
