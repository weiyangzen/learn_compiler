# Research: sources/linux/drivers/cpufreq/cpufreq_governor.h

## Purpose
This header defines the shared contracts, structs, macros, and callback signatures for CPUFreq demand-based governors. It is the common ABI between `cpufreq_governor.c`, governor-specific implementations like `ondemand`/`conservative`, and the governor sysfs attribute layer.

## Important APIs/Data Structures
- `struct dbs_data` stores shared tunables and the `gov_attr_set` backing the governor's sysfs kobject.
- `struct policy_dbs_info` stores per-policy runtime state: update mutex, sample timing, irq/work items, rate multiplier, idle-period tracking, and shared-policy flags.
- `struct cpu_dbs_info` stores per-CPU idle-time snapshots and the scheduler `update_util_data` hook.
- `struct dbs_governor` extends `struct cpufreq_governor` with DBS-specific allocator/init/start/limits/update callbacks and a `kobj_type`.
- `struct od_ops` defines the overridable powersave-bias callback used by ondemand.
- Helper macros `gov_show_one`, `gov_show_one_common`, `gov_attr_ro`, `gov_attr_rw`, and `CPUFREQ_DBS_GOVERNOR_INITIALIZER()` remove boilerplate for sysfs tunables and governor registration.

## Control Flow
- The header itself has no runtime flow, but it defines the lifecycle shape used by the common DBS code: `cpufreq_dbs_governor_init()`, `..._exit()`, `..._start()`, `..._stop()`, and `..._limits()`.
- Inline helpers like `to_dbs_data()`, `dbs_governor_of()`, and `gov_update_sample_delay()` define the object conversions and timing updates used throughout the implementation files.
- The `OD_NORMAL_SAMPLE`/`OD_SUB_SAMPLE` enum values encode the ondemand governor's alternating high/low frequency sample state machine.

## Dependencies
- Pulls in cpufreq core types, scheduler cpufreq hooks, irq_work, mutexes, sysfs, and kernel stat interfaces.
- Assumes `struct gov_attr_set` and `struct governor_attr` definitions from the public cpufreq governor attribute framework in `<linux/cpufreq.h>`.

## Integration Points
- Included directly by `cpufreq_governor.c`, `cpufreq_governor_attr_set.c`, `cpufreq_ondemand.h`, `cpufreq_ondemand.c`, and `cpufreq_conservative.c`.
- Provides the object-layout guarantees required for `container_of()` conversions between generic governor/sysfs infrastructure and governor-specific state.
- External users can consume the declared exported helpers `dbs_update()`, `sampling_rate_store()`, `gov_update_cpu_data()`, and ondemand powersave-bias registration functions.

## Risks
- This header defines embedded struct layouts, so field reordering or type changes are ABI-sensitive within the directory even if they are not UAPI.
- The macros assume exact tuner struct member names; diverging governor-specific field names will silently fail to compile or encourage incompatible duplicate code.
- Concurrency assumptions are encoded in the comments and field choices here; removing or repurposing fields like `work_count`, `sample_delay_ns`, or `policy_dbs->list` would break the common implementation.

## Test/Build Signals
- Build success for `cpufreq_governor.c`, `cpufreq_ondemand.c`, and `cpufreq_conservative.c` is the primary signal that these contracts remain coherent.
- Runtime signals show up indirectly through governor tunable sysfs files, shared/global tunable behavior, and scheduler-driven workqueue operation.
- Good maintenance checks include confirming the initializer macro still matches `struct cpufreq_governor` expectations and that object conversion helpers align with the actual embedding used in implementation files.
