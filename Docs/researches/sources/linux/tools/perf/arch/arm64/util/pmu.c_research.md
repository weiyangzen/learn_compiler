# Research: sources/linux/tools/perf/arch/arm64/util/pmu.c

## Purpose
- Reports arm64 core-PMU pipeline slots per cycle to perf's topdown/tool PMU code.

## Important APIs/Data Structures
- `tool_pmu__cpu_slots_per_cycle()` returns the parsed `caps/slots` value for the core PMU or zero if unavailable.
- `perf_pmus__find_core_pmu()` locates the core PMU.
- `perf_pmu__pathname_scnprintf()` constructs the sysfs capability path.

## Control Flow
- The function finds the core PMU, builds the `caps/slots` path, reads an unsigned long long, and returns it.
- If any step fails, the initialized zero value is returned.

## Dependencies
- Depends on perf PMU discovery and sysfs file-reading helpers.
- Requires arm64 PMU drivers to expose `caps/slots` for non-zero results.

## Integration Points
- Feeds generic tool PMU or topdown metric code that needs issue slots per cycle.
- Acts as the arm64 architecture implementation of a weak/common PMU capability hook.

## Risks
- Missing or malformed sysfs capability data silently returns zero.
- Only the first core PMU is considered, which may not represent heterogeneous systems perfectly.

## Test/Build Signals
- Build signal is successful arm64 perf compilation with PMU helpers.
- Runtime signal is topdown/tool PMU logic seeing a non-zero slot count on supported systems.
