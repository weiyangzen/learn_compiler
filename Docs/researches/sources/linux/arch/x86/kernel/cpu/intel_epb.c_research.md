# Research: sources/linux/arch/x86/kernel/cpu/intel_epb.c

## Purpose
This file manages Intel Energy Performance Bias (EPB) policy persistence and per-CPU sysfs exposure. It preserves EPB values across CPU hotplug and system sleep transitions and normalizes firmware-default `performance` values to a more balanced policy on first bring-up.

## Important APIs/data structures
- Per-CPU `saved_epb`: cached low 4-bit EPB value plus a saved marker bit.
- `intel_epb_save()` / `intel_epb_restore()`: low-level MSR save/restore helpers.
- Sysfs attribute `energy_perf_bias` in each CPU device’s `power` group.
- CPU hotplug callbacks `intel_epb_online()` and `intel_epb_offline()`.
- `intel_epb_init()`: `late_initcall` registration path.
- Model match table `intel_epb_normal[]`: overrides the default “normal” EPB value on selected Intel families.

## Control flow
During init, `intel_epb_init()` first checks `X86_FEATURE_EPB`, optionally adjusts the nominal “normal” bias from the model table, registers CPU hotplug callbacks, and registers syscore suspend/resume hooks.

On CPU offline or suspend paths, `intel_epb_save()` reads `MSR_IA32_ENERGY_PERF_BIAS` and stores the low EPB bits with an `EPB_SAVED` marker. On CPU online or resume paths, `intel_epb_restore()` reads the saved value if present; otherwise it treats the CPU as first boot and converts firmware value `0` (`performance`) into the chosen “normal” value, logging once. It then writes the updated low nibble back while preserving other MSR bits.

The sysfs handlers support symbolic strings like `performance`, `normal`, and `power`, or raw numeric values `0..15`, using per-CPU MSR accessors.

## Dependencies
- CPU hotplug framework and syscore PM infrastructure.
- CPU device model for per-CPU sysfs groups.
- MSR accessors and `X86_FEATURE_EPB`.
- `x86_match_cpu()` and `asm/cpu_device_id.h` model matching.

## Integration points
- Creates `/sys/devices/system/cpu/cpu*/power/energy_perf_bias`.
- Cooperates with suspend/resume and CPU hotplug so firmware EPB resets do not discard policy.
- Uses the generic x86 CPU device objects created by MCE/CPU subsystems.

## Risks
- EPB writes happen on CPU online/offline and resume paths; failures or wrong masking would alter platform power-performance behavior globally.
- The “performance means uninitialized firmware” heuristic is pragmatic but can override an intentional firmware policy on systems where `0` was deliberate.
- The saved-value marker is encoded in-band in one byte, so correctness depends on always masking to the low 4 EPB bits.

## Test/build signals
- Build signals: depends on `X86_FEATURE_EPB` support and CPU device infrastructure.
- Runtime signals: one-time warning when the kernel changes EPB from `performance` to `normal`, presence of the `energy_perf_bias` sysfs file, and persistence across suspend/resume or CPU hotplug.
