# Research: sources/linux/drivers/cpufreq/pxa3xx-cpufreq.c

## Purpose
- Implements cpufreq for PXA3xx processors by programming ACCR clock configuration fields for core and bus clocks.
- Exposes a pre-defined set of operating points for PXA300/310 and PXA320 variants.

## Important APIs/Data Structures
- `struct pxa3xx_freq_info`: describes CPU frequency, divider fields, and nominal voltages.
- `pxa300_freqs[]` and `pxa320_freqs[]`.
- `setup_freqs_table()`, `__update_core_freq()`, and `__update_bus_freq()`.

## Control Flow
- `cpufreq_init()` registers the driver only if `cpu_is_pxa3xx()`.
- `pxa3xx_cpufreq_init()` selects the right operating-point array, sets min/max and transition latency, allocates the cpufreq table, and attaches it to the policy.
- `pxa3xx_cpufreq_set()` accepts only CPU0, disables interrupts, updates the core PLL fields, then updates the bus-frequency fields.
- `pxa3xx_cpufreq_get()` delegates to `pxa3xx_get_clk_frequency_khz(0)`.

## Dependencies
- PXA3xx clock programming helpers such as `pxa3xx_clk_update_accr()`.
- CPU identification helpers from the PXA SoC code.
- Dynamic allocation for the generated cpufreq table.

## Integration Points
- Registers as `"pxa3xx-cpufreq"`.
- Uses the generic cpufreq frequency-table verification path.

## Risks
- Voltage fields exist in `struct pxa3xx_freq_info` but are not actively programmed here, so safety depends on platform assumptions outside this file.
- Only CPU0 is supported.
- Direct ACCR programming under disabled interrupts is sensitive to SoC-specific clock behavior.

## Test/Build Signals
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` requests startup validation.
- Initialization logs `"CPUFREQ support for PXA3xx initialized"` on success.
