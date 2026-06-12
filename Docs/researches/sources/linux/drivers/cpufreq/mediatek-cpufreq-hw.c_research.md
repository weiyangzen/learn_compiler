# Research: sources/linux/drivers/cpufreq/mediatek-cpufreq-hw.c

## Purpose
This driver supports MediaTek SoCs where dedicated cpufreq hardware exposes a LUT and performance-state registers. It turns that MMIO block into a cpufreq driver and, optionally, an Energy Model provider.

## Important APIs/data structures
- `struct mtk_cpufreq_priv` stores the variant descriptor and optional FDVFS base.
- `struct mtk_cpufreq_domain` holds the per-policy MMIO base, resource, LUT-derived frequency table, and domain OPP count.
- `struct mtk_cpufreq_variant` describes register offsets and whether the SoC uses hybrid DVFS/FDVFS.
- Main entry points are `mtk_cpufreq_hw_cpu_init()`, `mtk_cpufreq_hw_target_index()`, `mtk_cpufreq_hw_fast_switch()`, and `mtk_cpufreq_register_em()`.

## Control flow
- `mtk_cpufreq_hw_driver_probe()` first ensures every present CPU has a `cpu` regulator available, resolves the SoC variant from OF match data, performs optional variant init, stores private data, and registers the cpufreq driver.
- `mtk_cpu_resources_init()` resolves the performance domain from DT, maps the correct MMIO resource, computes register base pointers, and builds the frequency table by reading the hardware LUT until duplicate entries appear.
- `mtk_cpufreq_hw_cpu_init()` enables the cpufreq hardware, polls for `CPUFREQ_HW_STATUS` and `SVS_HW_STATUS`, sets transition latency, and marks fast switching as possible.
- Target changes either write a LUT index into `REG_FREQ_PERF_STATE` or, for hybrid FDVFS variants, push per-CPU target values into the FDVFS mailbox area.
- `mtk_cpufreq_hw_cpu_exit()` disables the hardware and releases the mapped region.

## Dependencies
- MMIO access, OF performance-domain parsing, cpufreq core, regulator framework, and Energy Model registration.
- Some variants also require `devm_of_iomap()` of an FDVFS register bank.

## Integration points
- Exposes `CPUFREQ_HAVE_GOVERNOR_PER_POLICY`, `CPUFREQ_IS_COOLING_DEV`, and `fast_switch`.
- Registers an EM callback that reads power directly from `REG_EM_POWER_TBL`.
- Uses DT `performance-domains` and platform memory resources as the primary hardware description.

## Risks
- LUT parsing assumes frequencies become duplicated at the end; unexpected hardware encoding could produce a malformed table.
- `request_mem_region()`/`ioremap()` are managed manually inside policy init/exit, so partial-failure cleanup matters.
- Hybrid FDVFS variants have a separate control path that can diverge from the plain index-write path.

## Test/build signals
- Good runtime signals are successful status polling, correct LUT-derived frequency tables, and nonzero latency readback.
- Variant-specific OF matches (`mediatek,cpufreq-hw` and `mediatek,mt8196-cpufreq-hw`) should both build and probe.
- EM registration and fast-switch behavior are key integration behaviors to verify.
