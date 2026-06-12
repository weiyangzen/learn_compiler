# Research: sources/linux/drivers/cpufreq/amd-pstate-ut.c

## Purpose
`amd-pstate-ut.c` is a self-test module for the AMD P-state driver. It validates that CPPC support exists, the driver is enabled, cached performance/frequency data is sane, mode transitions work, EPP sysfs behavior is correct, and the live frequency-attribute set matches the current mode.

## Important APIs/data structures
- `struct amd_pstate_ut_struct`: names each test and its handler.
- `amd_pstate_ut_cases[]`: ordered test registry.
- Module parameter:
  - `test_list`: comma-delimited subset selector.
- Core test helpers:
  - `amd_pstate_ut_acpi_cpc_valid()`
  - `amd_pstate_ut_check_enabled()`
  - `amd_pstate_ut_check_perf()`
  - `amd_pstate_ut_check_freq()`
  - `amd_pstate_ut_epp()`
  - `amd_pstate_ut_check_driver()`
  - `amd_pstate_ut_check_freq_attrs()`
- Uses AMD driver exports from `amd-pstate.h`:
  - `amd_pstate_get_mode_string()`
  - `amd_pstate_get_status()`
  - `amd_pstate_update_status()`
  - `amd_pstate_get_current_attrs()`
  - `store/show_energy_performance_preference()`
  - `amd_pstate_clear_dynamic_epp()`

## Control flow
- `amd_pstate_ut_init()` runs on module load, iterates `amd_pstate_ut_cases[]`, filters by `test_list`, and executes each test immediately.
- `amd_pstate_ut_acpi_cpc_valid()` checks for ACPI `_CPC`.
- `amd_pstate_ut_check_enabled()` reads `MSR_AMD_CPPC_ENABLE` when the platform uses MSR-based CPPC.
- `amd_pstate_ut_check_perf()` compares hardware performance capability registers against cached `struct amd_cpudata::perf`.
- `amd_pstate_ut_check_freq()` validates policy/cached frequency relationships and expected boost behavior.
- `amd_pstate_ut_epp()` temporarily switches to active mode, disables dynamic EPP if necessary, writes every raw EPP value and several named EPP strings, then reads them back for validation.
- `amd_pstate_ut_check_driver()` exercises mode transitions across disable/passive/active/guided.
- `amd_pstate_ut_check_freq_attrs()` independently derives expected attribute visibility and compares it to `amd_pstate_get_current_attrs()`.

## Dependencies
- Hard dependency on the AMD P-state driver internals and exports in `amd-pstate.h`.
- Uses ACPI CPPC helpers, cpufreq policy accessors, x86 MSR accessors, and online CPU iteration.
- Assumes `policy->driver_data` is an `struct amd_cpudata`.

## Integration points
- Integrates with live AMD P-state mode switching, not a mock environment.
- Validates sysfs-facing behavior indirectly through the exported show/store helpers rather than by opening sysfs files.
- Uses cpufreq core policy getters to inspect all online CPUs.

## Risks
- Tests mutate live driver state, especially mode and EPP configuration; they attempt to restore original state, but failures mid-test can leave the system in a different mode.
- The test module assumes a functioning AMD P-state stack and can report false negatives if loaded on unsupported hardware or with different platform-policy constraints.
- Dynamic EPP cleanup and restoration are intentionally best-effort and depend on current mode transitions succeeding.

## Test/build signals
- This file is itself the test signal: `module_init(amd_pstate_ut_init)` runs all selected tests at load time and logs success/failure lines per case.
- `test_list` supports focused regression checks without running the full suite.
- The empty `amd_pstate_ut_exit()` indicates the module is diagnostic and front-loads all work into initialization.
