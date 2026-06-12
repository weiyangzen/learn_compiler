# Research: sources/linux/drivers/cpufreq/amd-pstate.h

## Purpose
`amd-pstate.h` is the shared internal interface for the AMD P-state driver and its test code. It defines the core cached-performance structures, the per-CPU `amd_cpudata` record, mode enumeration, and a small set of exported helper declarations.

## Important APIs/data structures
- `union perf_cached`: compact cache for highest/nominal/lowest performance values plus min/max BIOS limit cache.
- `struct amd_aperf_mperf`: APERF/MPERF/TSC sample triple.
- `struct amd_cpudata`: central per-CPU state record containing:
  - QoS requests
  - cached CPPC request MSRs
  - cached performance/frequency data
  - preferred-core ranking
  - floor-performance state
  - measured frequency samples
  - boost/policy/EPP/dynamic-EPP state
  - power-supply notifier and platform-profile state.
- `enum amd_pstate_mode`: `UNDEFINED`, `DISABLE`, `PASSIVE`, `ACTIVE`, `GUIDED`.
- Exported declarations:
  - `amd_pstate_get_mode_string()`
  - `amd_pstate_get_status()`
  - `amd_pstate_update_status()`
  - `store/show_energy_performance_preference()`
  - `amd_pstate_clear_dynamic_epp()`
  - `amd_pstate_get_current_attrs()`

## Control flow
- The header has no runtime control flow, but it establishes the state model used by `amd-pstate.c` and validated by `amd-pstate-ut.c`.
- `amd_cpudata` is designed to cover both passive and EPP-active modes, which explains why it mixes frequency QoS, sampled frequency counters, raw EPP state, notifier state, and platform-profile state in one struct.

## Dependencies
- Includes `<linux/pm_qos.h>` and `<linux/platform_profile.h>`.
- Forward-declares `struct freq_attr` and `struct cpufreq_policy`-related helpers indirectly through function prototypes.

## Integration points
- Consumed by `amd-pstate.c` for implementation and `amd-pstate-ut.c` for introspection/testing.
- The exported helper declarations are the explicit interface that other AMD P-state-adjacent code can use without reaching into `amd-pstate.c` static internals.

## Risks
- Because `amd_cpudata` spans multiple feature sets, changes to one runtime mode can accidentally affect assumptions in another.
- `union perf_cached` optimizes space and bulk reads/writes, but it makes layout stability important for all code that copies or compares the cached value.

## Test/build signals
- Header-level build signal is limited to successful inclusion from both the main driver and the unit-test module.
- The presence of exported helper declarations indicates the driver is intentionally testable from a separate compilation unit.
