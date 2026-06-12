# Research: sources/gcc/libgomp/icv-device.c

## Purpose
`icv-device.c` implements device-related OpenMP API entry points on the host side. The file also defines the default host behavior for APIs that accelerator targets are expected to override.

## Important APIs/Data Structures
- Device-selection APIs: `omp_set_default_device`, `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_get_device_num`, `omp_is_initial_device`.
- Team-setting APIs for target regions: `omp_get_max_teams`, `omp_set_num_teams`, `omp_get_teams_thread_limit`, `omp_set_teams_thread_limit`.
- Uses `struct gomp_task_icv` through `gomp_icv(true/false)` and host globals `gomp_nteams_var` and `gomp_teams_thread_limit_var`.

## Control Flow
- `omp_set_default_device` stores the requested device in the current task ICV unless the special OpenMP 6.1 default marker is passed.
- `omp_get_default_device` lazily initializes target support when the stored value is still `INT_MIN`, which the file treats as implying mandatory target-offload initialization.
- `omp_get_initial_device` and `omp_get_num_devices` both route to `gomp_get_num_devices` on the host.
- `omp_is_initial_device` is hardcoded to `1` for the host implementation.
- Team-count setters only accept non-negative values and update global runtime defaults.

## Dependencies
- Depends on `libgomp.h` and `limits.h`.
- Uses target runtime hooks `gomp_init_targets_once` and `gomp_get_num_devices`.
- Exports alias symbols with `ialias`.

## Integration Points
- Complements `icv.c`, which handles non-device ICV APIs.
- Host-side target code, Fortran wrappers, and user OpenMP calls all rely on these entry points.
- Target-specific ports can replace or shadow parts of this behavior for accelerator execution environments.

## Risks
- The host assumption in `omp_is_initial_device` is correct only for host builds; any accidental reuse in a real device runtime would be wrong.
- Lazy initialization in `omp_get_default_device` introduces observable side effects into what looks like a getter.
- `gomp_nteams_var` and `gomp_teams_thread_limit_var` are global rather than task-scoped, so callers must rely on the wider runtime to interpret them correctly.

## Test/Build Signals
- Small file with stable exported ABI symbols; easy to cover with API-level tests.
- Behavior around `INT_MIN` and mandatory offload initialization is the main branch worth exercising.
- Alias emission confirms these are intended as public OpenMP entry points, not private helpers.
