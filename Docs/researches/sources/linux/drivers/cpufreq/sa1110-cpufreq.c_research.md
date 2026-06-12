# Research: sources/linux/drivers/cpufreq/sa1110-cpufreq.c

## Purpose
- Implements cpufreq for Intel SA1110 by recalculating SDRAM timing/refresh parameters and programming them in lockstep with the CPU clock divider register.
- Couples frequency transitions to a selected SDRAM timing profile.

## Important APIs/Data Structures
- `struct sdram_params` and `struct sdram_info`.
- `sdram_tbl[]`: built-in SDRAM timing database keyed by part name.
- `sdram_calculate_timing()`, `sdram_update_refresh()`, and `sa1110_target()`.
- External `sa11x0_freq_table` and `sa11x0_getspeed()` from the SA11x0 platform code.

## Control Flow
- `sa1110_clk_init()` runs at `arch_initcall` time, checks the CPU type, picks an SDRAM profile from the module parameter or machine defaults, copies it into `sdram_params`, and registers the cpufreq driver.
- `sa1110_cpu_init()` delegates to `cpufreq_generic_init()` with the platform-provided frequency table.
- `sa1110_target()` computes new SDRAM timings for the target frequency, temporarily accelerates refresh, disables interrupts, executes carefully aligned assembly to rewrite SDRAM control registers and `PPCR`, then restores normal refresh timing.

## Dependencies
- SA11x0 machine/platform code and SDRAM controller registers.
- CPU revision checks for documented errata handling.
- Inline assembly that must execute without SDRAM accesses in the critical window.

## Integration Points
- Registers as `"sa1110"`.
- Accepts the `sdram` module parameter to choose the SDRAM timing profile.
- Ties cpufreq policy directly to memory-controller retiming rather than just a clock API.

## Risks
- This is hardware-delicate code; the assembly sequence is designed specifically to avoid SDRAM access during controller reprogramming.
- Wrong SDRAM profile selection can destabilize the system.
- Transition latency is advertised as `0`, which reflects the old platform assumptions more than measured behavior.

## Test/Build Signals
- `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` is set, limiting governor behavior.
- `arch_initcall(sa1110_clk_init)` makes driver availability depend on early machine identification and SDRAM profile selection.
