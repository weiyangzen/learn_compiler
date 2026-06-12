# Research: sources/linux/drivers/memory/samsung/exynos5422-dmc.c

## Purpose
This file implements dynamic frequency and voltage scaling for the Exynos5422 Dynamic Memory Controller. It integrates clocks, regulator voltage, OPP tables, LPDDR3 timing calculation, devfreq, and DREX performance counters to adjust DMC frequency safely.

## Important APIs and Data Structures
`struct exynos5_dmc` is the central state object. It holds DREX0/DREX1 MMIO bases, clock-controller regmap, devfreq profile/device, OPP frequency/voltage table, computed timing register arrays, LPDDR3 timing pointers from DT, regulator, clock handles, devfreq-event counters, IRQ-mode performance state, and a mutex protecting rate/voltage changes.

`struct dmc_opp_table` stores one frequency/voltage pair. `struct timing_reg` describes timing bitfield names and positions. The static field arrays describe row, data, and power timing register packing.

Important callbacks are `exynos5_dmc_target()`, `exynos5_dmc_get_status()`, and `exynos5_dmc_get_cur_freq()` in `exynos5_dmc_df_profile`. The module parameter `irqmode` selects interrupt-driven counter estimation when DREX IRQs are available.

## Control Flow
Probe allocates the DMC state, maps two DREX resources, obtains the clock syscon, initializes the OPP-derived frequency table, gets the `vdd` regulator, initializes clock handles and current rate/voltage, computes DRAM timings from the referenced DDR node, enables pause-on-clock-switching, initializes either IRQ-mode or polling performance counters, and registers a simple-ondemand devfreq device.

Frequency changes start at `exynos5_dmc_target()`. The target OPP supplies the rate and voltage. The driver locks, switches to bypass-safe configuration, raises voltage if needed, switches the DMC clock parent to a stable bypass path, writes timing registers for the target BPLL rate, sets the BPLL rate, switches timing-bank selection back to BPLL timings, re-parents the DMC clock to BPLL, then lowers voltage if safe.

Timing calculation reads LPDDR3 timings and minimum cycle counts from DT. For each OPP, `create_timings_aligned()` converts picosecond timing constraints into register cycle counts and packs row/data/power registers. The highest OPP timing is also used for the fixed bypass clock path.

Performance accounting is either polling through devfreq-event devices or IRQ based. Polling reads event counters, reports busy/total counts shifted down, and restarts counters. IRQ mode configures DREX performance counters and approximates utilization from overflow timing in the threaded IRQ handler before calling `update_devfreq()`.

Remove disables the active counter mode and turns off the BPLL path clocks.

## Dependencies
The driver depends on clocks, regulators, PM OPP, devfreq, devfreq-event, platform MMIO, syscon regmap, interrupt handling, and LPDDR3 helper APIs from `jedec_ddr.h` and `of_memory.h`. Its Kconfig requires the simple-ondemand governor and devfreq-event support.

## Integration Points
The OF compatible is `samsung,exynos5422-dmc`. The DT node must provide two DREX resources, `samsung,syscon-clk`, clock names used by `exynos5_dmc_init_clks()`, a `vdd` regulator, OPP data, a `device-handle` pointing to DDR timing data, optional `devfreq-events` phandles for polling mode, and optional `drex_0`/`drex_1` IRQs for IRQ mode. The driver exposes behavior to the generic devfreq framework rather than a custom userspace API.

## Risks
The frequency-switching sequence is hardware-sensitive: incorrect parent switching, timing-bank selection, or voltage ordering can destabilize memory. `of_get_dram_timings()` allocates timing arrays using `TIMING_COUNT`, although indexing follows OPP count; this relies on OPP count not exceeding that allocation. IRQ mode uses heuristic utilization values based on overflow timing, so governor behavior is approximate. Clock name fallback for `mout_spll` handles two DT spellings, but other missing clocks fail probe.

## Test and Build Signals
Build requires `CONFIG_EXYNOS5422_DMC` and its devfreq dependencies. Probe success logs `DMC initialized, in irq mode: <n>`. Useful runtime checks include OPP table parsing, valid DDR timing node parsing, successful devfreq registration, rate transitions under load, regulator voltage changes ordered around clock changes, polling counter updates, and IRQ-mode threaded handler updates when `irqmode=1`.
