# Research: sources/linux/drivers/cpufreq/acpi-cpufreq.c

## Purpose
`acpi-cpufreq.c` is the legacy ACPI P-state cpufreq driver for x86 systems. It translates ACPI processor performance tables and control/status registers into a `cpufreq_driver`, supports both fixed-hardware (MSR) and system-I/O control paths, and optionally exposes boost control.

## Important APIs/data structures
- `struct acpi_cpufreq_data`: per-policy private state with resume flag, hardware access method, target ACPI performance CPU, shared frequency-domain mask, and read/write callbacks.
- `acpi_perf_data`: per-CPU `struct acpi_processor_performance` storage allocated by `acpi_cpufreq_early_init()`.
- Frequency access helpers:
  - `cpu_freq_read_intel()`, `cpu_freq_write_intel()`
  - `cpu_freq_read_amd()`, `cpu_freq_write_amd()`
  - `cpu_freq_read_io()`, `cpu_freq_write_io()`
- Transition path:
  - `acpi_cpufreq_target()`
  - `acpi_cpufreq_fast_switch()`
  - `check_freqs()` for strict verification mode.
- Registration objects:
  - `static struct cpufreq_driver acpi_cpufreq_driver`
  - `static struct platform_driver acpi_cpufreq_platdrv`

## Control flow
- Module bring-up starts at `acpi_cpufreq_init()` via `late_initcall()`, which probes the platform driver.
- `acpi_cpufreq_probe()` rejects disabled ACPI or an already registered cpufreq driver, runs `acpi_cpufreq_early_init()` to allocate/register ACPI performance data, configures boost exposure, then registers `acpi_cpufreq_driver`.
- `acpi_cpufreq_cpu_init()` is the main per-policy constructor:
  - allocates `acpi_cpufreq_data`
  - registers ACPI performance data for the CPU
  - resolves shared-domain semantics from `_PSD`
  - chooses MSR vs I/O backend from ACPI register space and CPU features
  - builds the descending `policy->freq_table`
  - derives transition latency and max frequency / boost ratio
  - enables fast-switch when coordination rules allow it.
- Runtime changes go through `acpi_cpufreq_target()` or `acpi_cpufreq_fast_switch()`, which write the next ACPI control value to one CPU or the full shared domain and optionally verify the observed frequency when `acpi_pstate_strict` is non-zero.
- `get_cur_freq_on_cpu()` reads current control/status state, detects BIOS changes behind the driver’s back, and forces a rewrite on the next target operation by setting `data->resume`.
- Teardown uses `acpi_cpufreq_cpu_exit()` per policy and `acpi_cpufreq_remove()` globally to unregister the driver and free the per-CPU ACPI performance data.

## Dependencies
- ACPI processor and CPPC support via `<acpi/processor.h>` and `<acpi/cppc_acpi.h>`.
- x86 MSR/cpu feature helpers from `<asm/msr.h>`, `<asm/cpufeature.h>`, and `<asm/cpu_device_id.h>`.
- cpufreq core APIs for policy creation, transition notification, and sysfs attrs.
- Optional boost handling depends on `CONFIG_X86_ACPI_CPUFREQ_CPB`.
- DMI and CPU-blacklist logic protect known broken systems.

## Integration points
- Integrates with the ACPI processor performance library through `acpi_processor_preregister_performance()`, `acpi_processor_register_performance()`, and `acpi_processor_unregister_performance()`.
- Exposes `freqdomain_cpus` sysfs, and conditionally `cpb`.
- Cooperates with scheduler invariance code through `arch_set_max_freq_ratio()` when boost frequency is unknown.
- Uses `acpi_processor_notify_smm()` to tell firmware the OS is managing performance.

## Risks
- BIOS correctness is critical: malformed `_PSS`, `_PSD`, or register-space declarations can reject the driver or produce wrong policy sharing.
- Fixed-hardware and I/O paths have different observability; system-I/O systems can only guess the initial current frequency.
- Shared-domain handling is subtle; the driver contains DMI and AMD-family overrides because firmware may misdescribe hardware coordination.
- Strict verification (`acpi_pstate_strict`) can turn transient hardware lag into `-EAGAIN` transition failures.
- Boost state has system-wide hardware effect but is exposed through per-policy sysfs semantics.

## Test/build signals
- Built as a platform driver module with `late_initcall(acpi_cpufreq_init)` and `module_exit(acpi_cpufreq_exit)`.
- `module_param(acpi_pstate_strict, uint, 0644)` is the main runtime validation knob.
- Multiple defensive signals are embedded:
  - CPU errata blacklist
  - SW_ANY DMI workaround
  - debug warnings when P0 is not max frequency or when boost/frequency state diverges from expectations.
