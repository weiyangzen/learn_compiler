# Research: sources/linux/drivers/cpufreq/cpufreq_ondemand.h

## Purpose
This header defines ondemand-specific extensions on top of the shared DBS governor layer, plus the architecture-dependent default heuristic for whether I/O wait time should count as busy CPU time.

## Important APIs/Data Structures
- `struct od_policy_dbs_info` embeds `policy_dbs_info` and adds low/high frequency dwell state plus the current `sample_type`.
- `struct od_dbs_tuners` defines the ondemand-specific tunable payload, currently just `powersave_bias`.
- `to_dbs_info()` converts a generic `policy_dbs_info` pointer back to the ondemand-specific wrapper.
- `od_should_io_be_busy()` is an inline policy helper: on x86 it defaults to true only for newer Intel families, elsewhere it returns false.

## Control Flow
- There is no runtime implementation here beyond inline helpers, but the header defines the state machine fields consumed by `cpufreq_ondemand.c`.
- `od_should_io_be_busy()` is evaluated during governor init to seed the default `io_is_busy` behavior.

## Dependencies
- Includes `cpufreq_governor.h` for all shared DBS types and `<asm/cpu_device_id.h>` on x86 for vendor/family matching.
- Tied directly to the ondemand governor implementation in `cpufreq_ondemand.c`.

## Integration Points
- Used exclusively by ondemand governor code to describe per-policy runtime state and default tuning behavior.
- The embedded `policy_dbs_info` layout is critical because the common DBS layer stores/recovers ondemand policy state through the generic parent type.

## Risks
- This is a layout header: any field changes must stay in sync with ondemand logic and the common DBS allocator/free callbacks.
- The default I/O-busy heuristic is architecture-sensitive and intentionally conservative; broadening it without evidence can regress power efficiency on platforms where I/O wait should not imply higher frequency.

## Test/Build Signals
- Build success for `cpufreq_ondemand.c` is the primary compile-time signal.
- Runtime signals show up indirectly as correct ondemand powersave-bias behavior and sensible defaults for the `io_is_busy` tunable on x86 versus non-x86 systems.
- Maintenance checks should confirm the inline conversion helper and sample-state fields still match the actual implementation.
