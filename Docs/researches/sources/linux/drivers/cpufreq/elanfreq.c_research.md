# Research: sources/linux/drivers/cpufreq/elanfreq.c

## Purpose
This file implements a cpufreq driver for AMD Elan SoCs by programming internal chipset registers that select one of a fixed set of core clock modes, including hyperspeed modes.

## Important APIs/Data Structures
- `struct s_elan_multiplier elan_multiplier[]` maps each supported mode to a frequency plus two chipset-register values.
- `elanfreq_table[]` is the cpufreq frequency table exposed to the core, using the multiplier array index as `driver_data`.
- `elanfreq_driver` is the cpufreq driver, using generic frequency-table verification, `elanfreq_target`, `elanfreq_get_cpu_frequency`, and `elanfreq_cpu_init`.
- Module/boot parameter `max_freq` limits the highest usable entry in the table.

## Control Flow
- `elanfreq_init()` first checks the CPU signature with `x86_match_cpu()` and then registers the cpufreq driver.
- `elanfreq_cpu_init()` verifies the exact AMD family/model, discovers the current frequency if `max_freq` was not provided, and invalidates any frequency-table entries above the allowed maximum.
- `elanfreq_get_cpu_frequency()` reads the clock-speed register through indexed I/O ports and decodes normal, 33 MHz, or hyperspeed modes into a frequency.
- `elanfreq_target()` writes the chipset force-mode and clock-speed registers in a fixed sequence: disable hyperspeed, wait for internal cleanup, program the CPU clock register, then re-enable the desired hyperspeed bit if needed.
- Module exit unregisters the driver.

## Dependencies
- Depends on x86 CPU identification, low-level I/O port access, cpufreq core APIs, and the generic frequency-table helper path.
- The command-line parser `elanfreq_setup()` exists only for built-in use and is deprecated in favor of the module parameter.

## Integration Points
- Registers as the `"elanfreq"` cpufreq driver and relies on the generic table-backed cpufreq policy management.
- Exposes current frequency through `->get`, so sysfs and the cpufreq core can read hardware state directly.

## Risks
- Register programming is hardware-specific and done with interrupts disabled; incorrect sequencing could leave the SoC in an undefined mode.
- The driver mutates the static frequency table in place when applying `max_freq`, which is safe for its single-policy use but not a pattern suited to shared multi-instance drivers.
- Only one exact CPU signature is accepted. If platform identification broadens without auditing the register semantics, transitions may become unsafe.

## Test/Build Signals
- Build success requires the x86 cpufreq path and low-level I/O support.
- Runtime signals include detection on the expected AMD Elan CPU only, creation of a bounded frequency table, and correct reporting of hyperspeed versus normal clock modes.
- Good regressions include boot/module parameter handling, current-frequency decoding, and transitions near the `max_freq` cutoff.
