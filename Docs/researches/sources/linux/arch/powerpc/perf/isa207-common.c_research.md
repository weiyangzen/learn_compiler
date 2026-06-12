# Research: sources/linux/arch/powerpc/perf/isa207-common.c

## Purpose
This file implements shared constraint solving, MMCR programming, alternative-event expansion, and memory profiling metadata decoding for ISA 2.07+ PowerPC PMUs. It is the core reusable engine behind modern POWER perf backends, especially Power8-derived designs and Power10’s extended format.

## Important APIs/data structures
- `isa207_pmu_format_group` exports the shared raw-event sysfs format fields for event, mark, combine, unit, PMC, cache selection, sampling, and threshold settings.
- `isa207_get_constraint()` converts a raw event into a packed `(mask, value)` resource constraint tuple, including PMC affinity, cache/L2/L3 grouping, sampling/threshold consistency, and EBB/BHRB rules.
- `isa207_compute_mmcr()` assigns PMCs and synthesizes `struct mmcr_regs` (`mmcr0`, `mmcr1`, `mmcr2`, `mmcra`, `mmcr3`) from a set of events and their perf attributes.
- `isa207_get_alternatives()` expands alternative encodings, including RUN-only substitutions for cycles and instructions.
- `isa207_get_mem_data_src()` and `isa207_get_mem_weight()` decode SIER/MMCRA/SIER2 data into perf memory-source and latency/weight fields.
- `isa3XX_check_attr_config()` validates Power10/Power11-era sampling and threshold attribute combinations.

## Control flow
- Event validation begins with helpers like `is_event_valid()`, `event_is_threshold()`, and `is_thresh_cmp_valid()`, which decide whether a raw encoding is acceptable for the active CPU generation.
- `isa207_get_constraint()` then builds the resource model. It verifies explicit PMC assignments, rejects invalid PMC5/6 uses, enforces cache-selector or radix-scope compatibility, folds threshold or fabric-match semantics into the constraint bits, and requires EBB/BHRB consistency.
- `isa207_compute_mmcr()` runs in two passes: first to mark already-reserved PMCs, then to assign free PMCs to unconstrained events and populate MMCR1/MMCRA/MMCR2/MMCR3 fields based on event encoding plus perf exclude/sample options.
- Memory-profile decoding follows the PMU interrupt save path: `isa207_get_mem_data_src()` reads saved SIER/MMCRA state from `pt_regs`, maps load/store source indices through `isa207_find_source()`, and annotates the perf memory data source. `isa207_get_mem_weight()` reads live MMCRA/SIER/SIER2 registers to derive latency and optional cycle subfields.
- `isa207_get_alternatives()` expands static alternatives and optionally adds RUN-state equivalents when `PPMU_ONLY_COUNT_RUN` is set.

## Dependencies
- Strongly depends on `isa207-common.h` for bit definitions and on CPU feature flags such as `CPU_FTR_ARCH_300` and `CPU_FTR_ARCH_31`.
- Reads live PMU SPRs (`MMCRA`, `SIER`, `SIER2`) and uses perf core structures such as `struct perf_event`, `struct pt_regs`, `union perf_mem_data_src`, and `struct mmcr_regs`.
- Intended to be called from PMU-specific `struct power_pmu` methods in generation-specific files.

## Integration points
- POWER10 delegates `get_constraint`, `compute_mmcr`, `get_mem_data_src`, `get_mem_weight`, and `disable_pmc` to this file.
- The exported `isa207_pmu_format_group` is reused by PMUs that want a shared raw-event sysfs ABI instead of defining their own minimal `event` format.
- Perf’s sampled memory-reporting pipeline depends on `isa207_get_mem_data_src()` and `isa207_get_mem_weight()` to translate Power-specific SIER state into generic perf sample fields.

## Risks
- The code mixes hardware-generation branches inside shared helpers, so regressions can affect several PMUs at once.
- Threshold validation is split across raw `config` and Power10 `config1`, which makes attribute handling brittle if callers omit `PPMU_HAS_ATTR_CONFIG1` or pass mismatched encodings.
- `isa207_get_mem_weight()` reads live SPRs rather than only saved interrupt context, which is efficient but sensitive to assumptions about call timing and CPU context.
- Incorrect constraint construction can lead to accepted but conflicting event sets, producing bad counter programming rather than obvious setup failures.

## Test/build signals
- Build signals include exported non-static helpers and the shared `isa207_pmu_format_group`.
- Runtime signals include successful scheduling of mixed event sets, correct PMC assignment in `hwc[]`, correct BHRB/EBB enablement, and meaningful perf memory-source/weight data on sampled events.
- Failure signals surface as `-1` from `isa207_get_constraint()` or `-EINVAL` from `isa3XX_check_attr_config()` when userspace requests reserved encodings.
