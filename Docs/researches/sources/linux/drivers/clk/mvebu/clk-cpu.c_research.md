# Research: sources/linux/drivers/clk/mvebu/clk-cpu.c

## Purpose
- Implements dynamic CPU clock control for Armada XP-style MVEBU systems, including off-CPU divider programming and on-CPU DFS requests through PMSU.

## Important APIs/Data Structures
- `struct cpu_clk` stores CPU index, parent name, MMIO base, and optional PMU DFS register address.
- `clk_cpu_recalc_rate()`, `clk_cpu_determine_rate()`, `clk_cpu_off_set_rate()`, and `clk_cpu_on_set_rate()` define the clock operations.
- Global `clk_data` exports one clock per possible CPU.

## Control Flow
- `of_cpu_clk_setup()` maps the clock-complex and optional PMU DFS regions, allocates per-CPU clock state, registers `cpu0..cpuN`, and adds a onecell provider.
- If the target CPU clock is enabled, `set_rate` routes through `clk_cpu_on_set_rate()`, which programs DFS ratio bits and triggers `mvebu_pmsu_dfs_request()`.
- If the clock is not enabled, `set_rate` directly rewrites divider registers and toggles smooth-reload bits.

## Dependencies
- Uses PMSU DFS support, SMP CPU enumeration, the common clock framework, and OF MMIO mapping.

## Integration Points
- Installed through `CLK_OF_DECLARE()` for `marvell,armada-xp-cpu-clock`.
- Also provides a trivial provider for `marvell,mv98dx3236-cpu-clock`, where no dynamic programming is implemented.

## Risks
- Dynamic frequency scaling is unavailable if the DT lacks the PMU DFS region; the driver logs only a warning during init and later returns `-ENODEV` on rate change.
- The cleanup/error path is manual and partial, with potential leaks of already registered clocks on failure.

## Test/Build Signals
- Build signal: early-init CPU clock provider.
- Runtime signal: warns when PMU DFS is absent and propagates DFS request failures from `mvebu_pmsu_dfs_request()`.
