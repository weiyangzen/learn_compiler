# Research: sources/linux/drivers/clk/tegra/clk-tegra124-emc.c

## Purpose
Implements the Tegra124 EMC clock as a critical, timing-aware common-clock node. Unlike simple mux/divider clocks, it ties CAR source/divider programming to external-memory-controller timing transitions described in DT and coordinated through callback hooks into the EMC driver.

## Important APIs/Data Structures
- `struct emc_timing`: one timing point with target EMC rate, required parent rate, parent index/clock, and `ram_code`.
- `struct tegra_clk_emc`: private state for the EMC clock, including current/previous parent, timing array, lock, deferred EMC-driver handle, and timing-change callback pointers.
- `emc_parent_clk_names[]`: allowable parent clocks.
- `emc_parent_clk_sources[]`: groups parent indices by underlying source family, used to determine when a backup timing is required.
- Core APIs:
  - `tegra124_clk_register_emc(...)`
  - `tegra124_clk_set_emc_callbacks(...)`
  - `tegra124_clk_emc_driver_available(...)`
- Core CCF ops in `tegra_clk_emc_ops`: `recalc_rate`, `determine_rate`, `set_rate`, `get_parent`.

## Control Flow
- `tegra124_clk_register_emc()` allocates `struct tegra_clk_emc`, scans child DT nodes under the CAR node for `nvidia,ram-code`, and for each matching subtree loads timing entries via `load_timings_from_dt()`.
- `load_one_timing_from_dt()` reads:
  - `clock-frequency`
  - `nvidia,parent-clock-frequency`
  - `emc-parent` clock reference
  It then validates the parent name against `emc_parent_clk_names[]`.
- `load_timings_from_dt()` appends timing entries, stamps them with the supplied RAM code, and sorts each RAM-code group by frequency.
- `emc_determine_rate()` reads the live RAM code using `tegra_read_ram_code()` and chooses the nearest acceptable timing at or above the requested rate, with a fallback downward when necessary.
- `emc_set_rate()` finds the exact timing entry for the requested rate and current RAM code. If the underlying source family stays the same but the parent rate must change, it first finds a backup timing with a different source using `get_backup_timing()` and applies that intermediate timing.
- `emc_set_timing()` performs the actual transition:
  - lazily resolves the EMC driver object through `emc_ensure_emc_driver()`
  - marks `changing_timing`
  - sets the parent clock to the required parent rate
  - prepares/enables the new parent
  - invokes `prepare_timing_change(emc, rate)`
  - under lock, writes source and divider into `CLK_SOURCE_EMC`
  - invokes `complete_timing_change(emc, rate)`
  - reparents the CCF node and disables the previous parent
- `tegra124_clk_set_emc_callbacks()` later publishes the EMC driver’s prepare/complete callbacks into the already-registered clock.

## Dependencies
- Linux CCF, platform/OF code, sorting, and MMIO.
- Tegra fuse access for RAM code.
- External EMC driver contract via `struct tegra_emc` and the callback types from `linux/clk/tegra.h`/shared headers.

## Integration Points
- Registered by `clk-tegra124.c` as clock ID `TEGRA124_CLK_EMC`.
- `tegra124_clk_src_onecell_get()` in the SoC driver defers EMC clock consumers until `tegra124_clk_emc_driver_available()` reports callbacks installed.
- DT must provide RAM-code-specific timing subnodes plus an `nvidia,external-memory-controller` phandle.
- The EMC driver is expected to call `tegra124_clk_set_emc_callbacks()` so this clock can coordinate memory timing changes.

## Risks
- EMC timing changes are tightly coupled to DT data quality; missing exact timing entries make requested rates impossible.
- Callback registration is asynchronous; until the EMC driver provides callbacks, transitions cannot proceed and the OF provider may return `-EPROBE_DEFER`.
- Backup-timing logic is necessary when the underlying source family remains the same but the parent rate changes; missing alternate-source timing entries cause failures.
- Error paths after enabling a new parent are carefully paired but still complex, making this file relatively sensitive to future edits.

## Test/Build Signals
- Runtime diagnostics include failures to read timing properties, invalid parent names, missing EMC driver, inability to find backup timings, and rate-switch failures.
- Successful integration signal is that EMC consumers can request supported rates and memory timings change without system instability.
- Build signal is successful compilation against Tegra EMC and fuse interfaces plus OF/platform support.
