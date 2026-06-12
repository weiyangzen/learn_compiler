# Research: sources/linux/drivers/cpufreq/sparc-us2e-cpufreq.c

## Purpose
- Adds cpufreq support for UltraSPARC-IIe by changing the ESTAR divisor and retuning memory-refresh behavior around the transition.

## Important APIs/Data Structures
- `struct us2e_freq_percpu_info`: per-CPU frequency table storage.
- Hardware helpers `read_hbreg()`, `write_hbreg()`, `self_refresh_ctl()`, `frob_mem_refresh()`, and `us2e_transition()`.
- Mapping helpers between cpufreq indices and ESTAR divisors.

## Control Flow
- `us2e_freq_init()` validates the SPARC implementation, allocates per-CPU table storage, and registers the driver.
- `us2e_freq_cpu_init()` builds a frequency table from the CPU's clock tick and the supported divisors.
- `us2e_freq_target()` sends an IPI to the target CPU, where `__us2e_freq_target()` reads the current ESTAR state and applies the required multi-step transition sequence, including self-refresh and refresh-counter adjustments when needed.
- Exit forces the CPU back to full speed and frees table storage.

## Dependencies
- SPARC64 low-level register access through ASI physical bypass operations.
- Platform clock tick helpers and SMP IPI support.

## Integration Points
- Registers as `"UltraSPARC-IIe"`.
- Uses cpufreq generic table verification but highly platform-specific target logic.

## Risks
- The transition sequence explicitly manipulates memory refresh and self-refresh, so mistakes can corrupt memory behavior.
- The table construction in `us2e_freq_cpu_init()` appears suspicious because later entries overwrite `table[2]`; that is a concrete maintenance risk worth reviewing.

## Test/Build Signals
- Module init gates on `tlb_type` plus manufacturer/implementation IDs.
- Transition latency is advertised as `0`, reflecting old hardware expectations rather than measured latency.
