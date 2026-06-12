# Research: sources/linux/drivers/cpufreq/cpufreq-nforce2.c

## Purpose
`cpufreq-nforce2.c` is an old chipset-driven cpufreq driver for NVIDIA nForce2 systems. It changes CPU frequency by adjusting front-side bus PLL settings in the southbridge rather than programming the CPU directly.

## Important APIs/data structures
- Global configuration:
  - `nforce2_dev`
  - `fid`
  - `min_fsb`
  - `max_fsb`
- Module parameters:
  - `fid`
  - `min_fsb`
- PLL/FSB helpers:
  - `nforce2_calc_fsb()`
  - `nforce2_calc_pll()`
  - `nforce2_write_pll()`
  - `nforce2_fsb_read()`
  - `nforce2_set_fsb()`
- cpufreq callbacks:
  - `nforce2_get()`
  - `nforce2_target()`
  - `nforce2_verify()`
  - `nforce2_cpu_init()`

## Control flow
- `nforce2_init()` detects the chipset with `nforce2_detect_chipset()` and then registers `nforce2_driver`.
- `nforce2_cpu_init()` supports only CPU0, reads the current FSB, derives or accepts the CPU multiplier (`fid`), computes min/max frequency bounds from boot FSB and configured safety distance, and publishes those limits to cpufreq.
- `nforce2_target()` translates target kHz into target FSB, wraps the change in cpufreq transition notifications, and calls `nforce2_set_fsb()`.
- `nforce2_set_fsb()` ensures PLL programming is enabled, then steps the FSB toward the target one MHz at a time by repeatedly recalculating and writing PLL values.
- `nforce2_get()` reports current frequency as current FSB times `fid`.
- Exit unregisters the cpufreq driver and drops the PCI device reference.

## Dependencies
- PCI configuration space access to nForce2 chipset registers.
- cpufreq core.
- Relies on `cpu_khz` for multiplier derivation when `fid` is not given.

## Integration points
- Registers a standalone cpufreq driver named `"nforce2"`.
- Uses cpufreq transition-begin/end notifications around FSB changes.

## Risks
- The file warns explicitly that the code may be dangerous; changing FSB through chipset PLL writes can destabilize the whole system.
- FSB stepping is based on reverse-engineered behavior and a brute-force PLL search.
- No automatic dynamic switching flags are enabled, reflecting the hardware risk and coarse control model.

## Test/build signals
- Chipset detection logs the revision and a warning that FSB changes may cause crashes and data loss.
- Module parameters let operators constrain the frequency range manually.
- `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` is an important policy signal: this driver is intentionally conservative.
