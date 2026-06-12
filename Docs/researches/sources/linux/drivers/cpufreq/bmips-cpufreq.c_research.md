# Research: sources/linux/drivers/cpufreq/bmips-cpufreq.c

## Purpose
`bmips-cpufreq.c` is a small Broadcom BMIPS cpufreq driver that scales CPU frequency by changing a clock-divider field in BMIPS mode registers and exposes a synthetic frequency table derived from the high-precision timer frequency.

## Important APIs/data structures
- `enum bmips_type`: distinguishes BMIPS5000 and BMIPS5200.
- `struct cpufreq_compat`: per-compatible configuration containing SoC type, clock multiplier, and number of frequency points.
- `bmips_cpufreq_compat[]`: DT-compatible table.
- Main helpers:
  - `bmips_cpufreq_get_freq_table()`
  - `bmips_cpufreq_get()`
  - `bmips_cpufreq_target_index()`
  - `bmips_cpufreq_init()`

## Control flow
- `bmips_cpufreq_driver_init()` scans DT CPU nodes for a supported compatible and stores the matching config in global `priv`.
- It then registers `bmips_cpufreq_driver`.
- `bmips_cpufreq_init()` builds a frequency table by taking the HPT-derived CPU frequency and dividing by powers of two, then hands that to `cpufreq_generic_init()`.
- `bmips_cpufreq_get()` reads the current divider from Broadcom mode registers and converts it back to kHz.
- `bmips_cpufreq_target_index()` writes the new divider selection into the same mode register block.
- `bmips_cpufreq_exit()` frees the dynamically allocated table.

## Dependencies
- Depends on Broadcom BMIPS CPU register helpers such as `read_c0_brcm_mode()` and `change_c0_brcm_mode()`.
- Uses `mips_hpt_frequency` as the base timing/frequency source.
- Uses DT CPU compatibles for enablement.

## Integration points
- Registers a standalone cpufreq driver named `"bmips"`.
- Relies on generic cpufreq table verification and initialization helpers.

## Risks
- Frequency derivation assumes a stable relationship between `mips_hpt_frequency`, `clk_mult`, and actual CPU frequency.
- Only divider-based scaling is supported; unsupported BMIPS types return `-ENOTSUPP`.
- Global `priv` means only one compatible configuration is assumed system-wide.

## Test/build signals
- Driver only registers if a supported CPU compatible is found in DT.
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` is set, indicating the core should validate initial hardware state.
- Runtime `pr_info("%s: registered\n", ...)` marks successful policy bring-up.
