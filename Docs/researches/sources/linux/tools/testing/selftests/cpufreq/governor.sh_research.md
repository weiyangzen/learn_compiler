# Research: sources/linux/tools/testing/selftests/cpufreq/governor.sh

## Purpose
Provides helpers for backing up, switching, restoring, and inspecting cpufreq governors across policies.

## Important APIs/Data Structures
Defines find_gov_directory(), find_current_governor(), backup_governor(), restore_governor(), __switch_governor(), __switch_governor_for_cpu(), switch_governor(), switch_show_governor(), call_for_each_governor(), and shuffle_governors_for_all_cpus().

## Control Flow
For each policy, the script saves the current governor and possibly current userspace frequency, iterates scaling_available_governors, switches to each governor, dumps governor-specific files when present, then restores the original state.

## Dependencies
Requires cpufreq policy directories, scaling_governor and scaling_available_governors files, and helper functions from cpu.sh/cpufreq.sh.

## Integration Points
Used by cpufreq_basic_tests, module governor tests, and special lockdep/race reproducer paths.

## Risks
Global CUR_GOV/CUR_FREQ state is shared, so concurrent use could restore the wrong policy state. Some comparisons use bash-specific operators and assume sourced execution under bash.

## Test/Build Signals
Pass is implicit through successful governor writes and final restoration; switch_governor returns 1 when a governor is unavailable so callers can skip that policy path.
