# Research: sources/linux/arch/x86/kernel/cpu/rdrand.c

## Purpose
This file performs an early sanity check for hardware random instructions and disables `RDRAND`/`RDSEED` on platforms that exhibit obviously broken behavior.

## Important APIs/data structures
- `x86_init_rdrand(struct cpuinfo_x86 *c)`: the only entry point.
- Local policy constants:
  - `SAMPLES = 8`
  - `MIN_CHANGE = 5`

## Control flow
If the CPU lacks `X86_FEATURE_RDRAND`, the function returns immediately. Otherwise it collects eight samples via `rdrand_long()`, counts how many differ from the previous sample, and treats read failure or insufficient variation as a hardware failure. On failure it clears both `X86_FEATURE_RDRAND` and `X86_FEATURE_RDSEED` in the provided CPU capability set and emits an emergency log.

## Dependencies
- x86 arch-random helpers.
- `cpuinfo_x86` capability mutation helpers.
- Kernel logging.

## Integration points
- Runs during x86 CPU feature initialization.
- Influences later feature-based dispatch: code that checks `cpu_feature_enabled()` or `cpu_has()` will see the capabilities cleared.

## Risks
- This is a heuristic, not a full hardware validation suite; false negatives or false positives are possible.
- Clearing `RDSEED` together with `RDRAND` is conservative and intentionally broad.

## Test/build signals
- Build coverage is straightforward.
- Runtime signal is the `pr_emerg()` line and subsequent absence of `rdrand`/`rdseed` from reported features on faulty systems.
