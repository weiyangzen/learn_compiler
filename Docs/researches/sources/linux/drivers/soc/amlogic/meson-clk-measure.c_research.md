# Research: sources/linux/drivers/soc/amlogic/meson-clk-measure.c

## Purpose
Provides a debugfs clock-measurement driver for many Amlogic Meson SoCs. It maps SoC-specific measurement source IDs to names and exposes per-clock and summary frequency measurements.

## Important APIs/data structures
Core data types are `struct meson_msr_id`, `struct msr_reg_offset`, `struct meson_msr_data`, and `struct meson_msr`. Static clock tables describe M8, GX, AXG, G12A, SM1, C3, and S4 measurement inputs. `meson_measure_id()` performs a hardware measurement; `meson_measure_best_id()` retries with shorter gates if the counter saturates.

## Control flow
Probe copies match-data clock tables into device-managed memory, maps the MMIO resource, creates a regmap, copies register offsets, and creates debugfs files under `meson-clk-msr`. A debugfs read locks `measure_lock`, programs duration and clock source, starts the measurement, polls until not busy, disables measurement, reads the count, and converts it to hertz.

## Dependencies
Depends on platform/OF match data, regmap MMIO, debugfs, bitfield helpers, and polling helpers. It is selected by `MESON_CLK_MEASURE`.

## Integration points
The driver binds to `amlogic,*-clk-measure` compatibles and exposes debugfs files used by developers to inspect internal SoC clocks. It does not register clocks with the common clock framework.

## Risks
The measurement interface is debugfs-only and serialized globally by a static mutex. Saturating measurements return `-EINVAL` and trigger shorter retries; persistent saturation propagates as read failure. Debugfs directories are created without explicit cleanup paths, relying on debugfs/platform lifetime semantics.

## Test/build signals
Build requires `CONFIG_DEBUG_FS` paths to compile cleanly and `REGMAP_MMIO`. Runtime validation is reading `measure_summary` and per-clock files and checking plausible rates/precision across supported compatibles.
