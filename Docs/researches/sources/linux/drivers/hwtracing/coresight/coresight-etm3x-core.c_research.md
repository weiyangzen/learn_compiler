# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm3x-core.c

## Purpose
This file implements the CoreSight ETMv3/PTM source driver. It probes AMBA ETM/PTM devices, discovers hardware capabilities, registers CoreSight source devices, integrates with the ETM perf PMU, programs ETMv3 trace registers for sysfs or perf sessions, handles CPU hotplug, and manages basic runtime clock power.

## Important APIs/Data Structures
`boot_enable` is a module parameter that enables sysfs tracing at boot. `etmdrvdata[NR_CPUS]` maps CPUs to ETMv3 private data for hotplug callbacks. `hp_online` stores the dynamic CPU hotplug state.

Power and programming helpers include `etm_os_unlock()`, `etm_set_pwrdwn()`, `etm_clr_pwrdwn()`, `etm_set_pwrup()`, `etm_clr_pwrup()`, `etm_set_prog()`, `etm_clr_prog()`, and `coresight_timeout_etm()`.

Configuration helpers include `etm_set_default()`, `etm_config_trace_mode()`, and `etm_parse_event_config()`. The supported perf options are limited by `ETM3X_SUPPORTED_OPTIONS`: cycle-accurate trace, timestamp, and return stack.

CoreSight source callbacks are `etm_enable()`, `etm_disable()`, and `etm_cpu_id()`, published through `etm_source_ops` and `etm_cs_ops`.

Probe and lifecycle APIs include `etm_probe()`, `etm_remove()`, `etm_init()`, and `etm_exit()`.

## Control Flow
Module init registers CPU hotplug states through `etm_hp_setup()` and then registers the AMBA driver. Probe allocates `struct etm_drvdata`, maps the AMBA resource, initializes clocks and locking, resolves CPU affinity, runs `etm_init_arch_data()` on the target CPU, validates the architecture, seeds default configuration, gathers CoreSight platform data, registers a CoreSight source, creates the perf PMU CPU symlink, stores `etmdrvdata[cpu]`, and optionally enables tracing for `boot_enable`.

Hardware discovery unlocks OS and CoreSight locks, powers up trace registers, sets programming mode, reads `ETMIDR`, `ETMCR`, `ETMCCER`, and `ETMCCR`, derives comparator/counter/external/context-ID counts, clears self-claim state, and powers the unit back down.

Sysfs enable takes the driver spinlock, records the path trace ID, and uses `smp_call_function_single()` to program the ETM on its owning CPU through `etm_enable_sysfs_smp_call()`. Perf enable requires the current CPU to match the ETM CPU, takes `CS_MODE_PERF`, parses the perf event attributes, records the trace ID from the path, and calls `etm_enable_hw()`.

`etm_enable_hw()` claims the CoreSight device, powers and unlocks the trace unit, enters programming mode, writes all relevant shadow config registers, writes the trace ID, then clears programming mode to start tracing. Disable paths set programming mode, read back sequencer/counter state for sysfs visibility, power down, disclaim the device, and clear the CoreSight mode.

CPU hotplug callbacks re-enable sticky sysfs sessions on online/start and disable hardware during dying CPU transitions.

## Dependencies
The driver depends on AMBA bus probing, CoreSight registration and path mode APIs, CoreSight trace-ID helpers, perf event attributes, CPU hotplug, SMP cross-calls, runtime PM clocks, and ETMv3 register definitions from `coresight-etm.h`.

## Integration Points
`coresight-etm3x-sysfs.c` supplies `coresight_etm_groups` for the registered CoreSight device. `coresight-etm-perf.c` supplies PMU registration, per-CPU source discovery, AUX setup, and sink integration. The CoreSight framework calls this file's source ops when paths are enabled or disabled.

## Risks
Programming must run on the CPU owning the ETM. The code explicitly uses `smp_call_function_single()` for sysfs and validates CPU identity for perf; bypassing that would risk accessing powered-down or wrong-core trace registers.

Trace ID release differs between sysfs and perf: sysfs releases on reset, while perf releases when AUX session data is freed. Mixing those ownership rules can break trace decode.

The source snippets show duplicated declarations and a duplicated `return ret;`. If those are present in the compiled source, they are build-quality issues; duplicated declarations in one scope would be fatal.

Mode filtering via address comparators consumes comparator pair 0 and assumes a full address range. This can conflict with later sysfs comparator programming if reset/default state is not understood.

## Test/Build Signals
Build signals include successful AMBA driver compilation for `coresight-etm3x`, resolution of `coresight_etm_groups`, and no duplicate declaration errors.

Runtime signals include probe logs such as `ETM 3.3`, `ETM 3.5`, or `PTM 1.x` initialized, `/sys/bus/event_source/devices/cs_etm/cpuN` symlinks, readable sysfs attributes, successful `coresight_enable_sysfs()`, and perf AUX sessions that allocate a path and receive stable trace IDs.

