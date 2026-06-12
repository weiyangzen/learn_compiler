# Research: sources/linux/tools/perf/tests/pmu.c

## Purpose
Tests sysfs PMU parsing, event name policy, PMU name comparison, wildcard matching, and preservation of user-set PMU config bits.

## Important APIs/Data Structures
Local setup/cleanup is `test_pmu_get()` and `test_pmu_put()`, which create a fake sysfs PMU directory. Test entry points include `test__pmu_format()`, `test__pmu_usr_chgs()`, `test__pmu_events()`, `test__pmu_event_names()`, `test__name_len()`, `test__name_cmp()`, and `test__pmu_match()`.

## Control Flow
The fake PMU exposes `type`, `format`, and `events` files. Tests parse explicit terms and named events, check expected `config/config1/config2` bit packing, verify `evsel__set_config_if_unset()` behavior, scan real sysfs PMU event names for allowed casing, and exercise suffix-aware PMU matching.

## Dependencies
Uses filesystem operations, `perf_pmus__add_test_pmu()`, parse-events, PMU config helpers, sysfs mount discovery, fncache file availability, and libc directory APIs.

## Integration Points
Registered as `Sysfs PMU tests`; it covers the sysfs-facing PMU contract used by perf event parsing and PMU discovery.

## Risks
The cleanup uses `system("rm -fr ...")` on a generated temp path, so path construction must remain safe. The real sysfs event-name check can fail due to platform PMU driver naming choices.

## Test/Build Signals
Seven test cases return `TEST_OK`, `TEST_FAIL`, or sometimes `TEST_SKIP` for parse errors related to inaccessible trace events. Expected packed config constants are the strongest regression signals.
