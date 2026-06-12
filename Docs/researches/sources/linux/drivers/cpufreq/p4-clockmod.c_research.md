# Research: sources/linux/drivers/cpufreq/p4-clockmod.c

## Purpose
`p4-clockmod.c` is a legacy cpufreq driver that implements apparent frequency scaling on Pentium 4/Xeon-era Intel CPUs by changing thermal clock-modulation duty cycles, not by true voltage/frequency DVFS.

## Important APIs/data structures
- `p4clockmod_table[]` maps cpufreq entries to duty-cycle encodings like `DC_25PT`, `DC_50PT`, and `DC_DISABLE`.
- `has_N44_O17_errata[]` tracks CPUs that cannot safely use the lowest modulation states.
- Main helpers are `cpufreq_p4_setdc()`, `cpufreq_p4_target()`, `cpufreq_p4_get_frequency()`, and `cpufreq_p4_get()`.

## Control flow
- `cpufreq_p4_init()` late-registers the driver only on Intel CPUs with the thermal control feature and ACPI support.
- `cpufreq_p4_cpu_init()` identifies sibling CPUs, applies errata workarounds, may recalibrate `cpu_khz` on early P4 desktop parts, computes the stock frequency, and populates the cpufreq table as fractions of that stock rate.
- `cpufreq_p4_target()` applies the selected duty cycle to every logical sibling in the policy CPU mask because modulation is shared at the core/thread level.
- `cpufreq_p4_setdc()` reads/writes `MSR_IA32_THERM_CONTROL`, optionally substituting safer values for errata-affected parts.
- `cpufreq_p4_get()` reads back current modulation state and translates it into an apparent frequency.

## Dependencies
- Intel x86 MSRs, topology sibling masks, SpeedStep helper library, cpufreq core, and ACPI feature availability.

## Integration points
- Registers as cpufreq driver `p4-clockmod` with a standard table-based target path.
- Intentionally does not export a module device table so it is not auto-loaded.

## Risks
- This is not real DVFS; it reduces effective execution throughput via duty-cycle throttling and can interact badly with thermal throttling.
- Hardware errata require specific low-state avoidance.
- Applying state per logical CPU sibling is mandatory; missing that would desynchronize shared hardware behavior.

## Test/build signals
- Useful runtime signals are the one-time warnings steering users to `acpi-cpufreq` or other SpeedStep drivers on better-supported CPUs.
- The errata-based invalidation of low entries should be validated on affected model/stepping combinations.
- Because it is late-init and not auto-loaded, successful manual load/bind is itself a signal.
