# Research: sources/linux/drivers/cpufreq/e_powersaver.c

## Purpose
This file implements the VIA Centaur Enhanced PowerSaver cpufreq driver for C7-class x86 processors, programming model-specific registers (MSRs) to change multipliers and voltages.

## Important APIs/Data Structures
- `struct eps_cpu_data` stores the front-side bus estimate, optional BIOS limit, and a flexible-array cpufreq frequency table containing encoded MSR states in `driver_data`.
- `eps_cpu[]` is the per-CPU pointer array, though the driver effectively supports only CPU0.
- `eps_driver` is the registered cpufreq driver, using generic table verification, `eps_target`, `eps_cpu_init`, `eps_cpu_exit`, and `eps_get`.
- Module parameters `freq_failsafe_off`, `voltage_failsafe_off`, `ignore_acpi_limit`, and `set_max_voltage` steer safety checks and table construction.

## Control Flow
- Module init `eps_init()` validates CPU vendor/family/feature support and registers the cpufreq driver.
- `eps_cpu_init()` runs only for CPU0. It identifies the processor brand from vendor MSRs, ensures Enhanced PowerSaver is enabled, reads current/min/max multiplier and voltage capabilities, enforces optional failsafe checks, derives the FSB from `cpu_khz`, optionally consults ACPI BIOS limits, optionally caps max voltage, and finally builds a frequency table whose `driver_data` packs multiplier and voltage.
- `eps_target()` indexes into that table and calls `eps_set_state()`, which waits for the hardware to become idle, writes `MSR_IA32_PERF_CTL`, then polls until the transition completes.
- `eps_get()` reads `MSR_IA32_PERF_STATUS` and reconstructs the active frequency from the stored FSB and current multiplier.
- `eps_cpu_exit()` frees the allocated table, and module exit unregisters the cpufreq driver.

## Dependencies
- Depends on x86-specific MSR/TSC/CPU-ID support, the cpufreq core and frequency-table helpers, and optional ACPI processor performance registration.
- Uses `cpu_khz` as part of FSB derivation and assumes the processor exposes the documented PowerSaver MSRs.

## Integration Points
- Registers as the `"e_powersaver"` cpufreq driver and uses the standard cpufreq table-based policy flow.
- ACPI integration is limited to querying BIOS speed limits through a minimally initialized `acpi_processor_performance` object.
- Safety behavior is partly user-configurable through module parameters, which can loosen the driver's hardware sanity checks.

## Risks
- This is direct MSR programming on older x86 hardware. Incorrect state encoding or overly permissive module parameters can destabilize the system.
- The driver assumes CPU0-only semantics while storing pointers in `eps_cpu[]`; SMP extension would need real shared-policy handling.
- ACPI-limit handling is optional and minimal; if firmware and hardware disagree, user overrides can bypass protective checks.
- Polling loops in `eps_set_state()` timeout after a fixed number of iterations and return `-ENODEV`; partial transitions are not deeply recovered.

## Test/Build Signals
- Build success requires the relevant x86 and optional ACPI processor support.
- Runtime signals include CPU-brand identification messages, printed multiplier/voltage limits, and successful creation of a policy/frequency table on supported VIA C7 hardware only.
- Useful regressions include exercising the failsafe parameters, ACPI limit enforcement, and verifying `eps_get()` matches actual post-transition multipliers.
