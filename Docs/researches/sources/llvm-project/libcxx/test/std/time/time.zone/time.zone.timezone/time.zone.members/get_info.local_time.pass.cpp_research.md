# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.timezone/time.zone.members/get_info.local_time.pass.cpp

## Purpose
Validates `std::chrono::time_zone::get_info(local_time<Duration>) const`, especially unique, nonexistent, and ambiguous local-time classification around transitions.

## Important APIs/Data Structures
Uses helpers `to_sys_seconds`, `to_local_seconds`, `assert_equal(sys_info)`, and `assert_equal(local_info)`. Exercises `time_zone`, `local_info`, `sys_info`, `locate_zone`, and `get_tzdb().zones`.

## Control Flow
Named tests cover GMT, out-of-range fixed offsets, Indian/Kerguelen, Antarctica/Rothera, Asia/Hong_Kong, Europe/Berlin, Europe/Dublin, and America/St_Johns. `validate_transitions` walks every zone's adjacent `sys_info` intervals from 1800 to 2100 and probes local instants before, inside, and after unique/gap/overlap transitions. `main` runs manual fixtures then validates all loaded zones.

## Dependencies
Requires C++20, filesystem, localization, tzdb, and `long_tests`, but is currently unsupported for all targets due to an investigation TODO. Includes chrono, algorithm, cassert, format, and libc++ diagnostics.

## Integration Points
Directly tests local-time resolution used by `zoned_time`, ambiguous/nonexistent exceptions, and timezone conversion APIs.

## Risks
Uses the system-provided tzdb, so historical corrections or future rule changes can break expected fixture data. The transition sweep is broad and can be expensive. The all-target unsupported directive means it may be dormant until the TODO is resolved.

## Test/Build Signals
When enabled, passing signals correct local-time classification at transition boundaries for manual cases and all database zones.
