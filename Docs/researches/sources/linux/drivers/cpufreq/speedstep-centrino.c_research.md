# Research: sources/linux/drivers/cpufreq/speedstep-centrino.c

## Purpose
This driver implements Intel Enhanced SpeedStep support for Pentium M era CPUs that expose MSR-based performance control. It is table-driven: the file carries known CPU IDs, model strings, and frequency/voltage operating-point tables, then registers a `cpufreq_driver` that exposes those states to the generic CPUFreq core.

## Important APIs/Data Structures
- `struct cpu_id` and `struct cpu_model` describe supported steppings and their matching frequency tables.
- `models[]` holds the hard-coded Banias/Dothan operating points.
- `centrino_cpu_init_table()` matches CPU model ID strings and installs the per-CPU `struct cpu_model *`.
- `extract_clock()`, `get_cur_freq()`, and MSR accesses via `rdmsr_on_cpu()` / `wrmsr_on_cpu()` implement runtime state decoding and switching.
- `centrino_driver` wires `.init`, `.exit`, `.target_index`, `.get`, and generic table verification into CPUFreq.

## Control Flow
- `centrino_init()` first filters by a broad `x86_cpu_id` table and then registers the driver.
- `centrino_cpu_init()` validates vendor and `X86_FEATURE_EST`, only accepts CPU0, resolves the detailed model table, enables EST in `MSR_IA32_MISC_ENABLE` if needed, and exposes the chosen `freq_table`.
- `centrino_target()` maps a requested table index to an MSR value and writes `MSR_IA32_PERF_CTL` on the CPUs in the shared policy domain.
- `get_cur_freq()` reads `MSR_IA32_PERF_STATUS`, with a fallback to `MSR_IA32_PERF_CTL` when transient hardware values do not map cleanly to the static table.

## Dependencies
- CPUFreq core interfaces from `<linux/cpufreq.h>`.
- x86 feature and MSR helpers from `<asm/msr.h>`, `<asm/processor.h>`, `<asm/cpufeature.h>`, and `<asm/cpu_device_id.h>`.
- Optional table support depends on `CONFIG_X86_SPEEDSTEP_CENTRINO_TABLE`.

## Integration Points
- Feeds a classic `cpufreq_frequency_table` into the CPUFreq governors.
- Shares model metadata through per-CPU storage for later `.get` and `.target_index` calls.
- Competes conceptually with `acpi-cpufreq`; the file explicitly suggests falling back to ACPI when no exact voltage table match exists.

## Risks
- Hardware support is intentionally narrow; mismatched model strings or missing table entries reject otherwise similar CPUs.
- Frequency control is based on MSR values and hard-coded tables, so incorrect tables would directly affect voltage/frequency selection.
- SMP handling is best-effort and uses policy sharing semantics; a partial failure during multi-CPU writes needs rollback.

## Test/Build Signals
- Built as the x86 Centrino SpeedStep driver and entered through `late_initcall(centrino_init)`.
- Positive runtime signals are successful EST enablement, a populated `policy->freq_table`, and stable `get_cur_freq()` readings.
- Negative signals include `-ENODEV` for unsupported CPUs, no exact table match, or failure to enable `MSR_IA32_MISC_ENABLE_ENHANCED_SPEEDSTEP`.
