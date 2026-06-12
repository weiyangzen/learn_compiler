# Research: sources/gcc/libgomp/env.c

## Purpose
`env.c` owns OpenMP/OpenACC runtime environment parsing and the initial-control-variable bootstrap for `libgomp`. It establishes defaults, records per-device overrides, projects host-visible settings into globals, and implements `omp_display_env`.

## Important APIs/Data Structures
- Default/global state: `gomp_default_icv_values`, `gomp_global_icv`, `gomp_cancel_var`, `gomp_target_offload_var`, `gomp_max_task_priority_var`, `gomp_def_allocator`, `gomp_debug_var`.
- Override tracking lists: `gomp_initial_icv_list` for host/`_ALL`/`_DEV`/`_DEV_X` initial values and `gomp_offload_icv_list` for host-device copied settings.
- Parsing tables: `envvars[]` describes recognized `OMP_*` variables and `host_envvars[]` defines which parsed values flow into host globals.
- Exported helpers: `omp_display_env`, `gomp_get_icv_flag`, `gomp_get_initial_icv_item`.
- Lifecycle hooks: constructor `initialize_env` and destructor `cleanup_env`.

## Control Flow
- The constructor runs at library load:
  - checks generated OpenMP constants,
  - initializes thread-count state and fallback locks,
  - seeds a no-suffix host ICV record,
  - scans `environ` for `OMP_*` variables,
  - classifies each as host, `_DEV`, `_ALL`, or `_DEV_<n>`,
  - parses values through table-driven callbacks,
  - sets per-ICV presence bits in each `gomp_icv_list` node.
- After scanning, it resolves host globals by precedence: no-suffix host value first, then `_ALL`, then defaults.
- It applies policy fixups such as deprecated `OMP_NESTED` handling, default-device fallback when offload is not mandatory, and later `GOMP_*` affinity/debug/spincount parsing.
- `omp_display_env` reconstructs the effective environment display by combining host globals with stored initial records and prints them to `stderr`.
- `cleanup_env` tears down allocator state if `OMP_ALLOCATOR` created a runtime allocator object.

## Dependencies
- Depends on `libgomp.h`, generated constants, `secure_getenv.h`, `environ.h`, `spincount.h`, `thread-stacksize.h`, and non-offloaded builds additionally depend on `libgomp_f.h`, `oacc-int.h`, libc parsing/printing headers, and allocator/affinity helpers.
- Uses target initialization via `gomp_init_targets_once` when `OMP_DEFAULT_DEVICE` remains lazy.

## Integration Points
- Supplies the initial values consumed later by `icv.c`, `icv-device.c`, Fortran wrappers, affinity code, allocator code, and target/offload paths.
- The `gomp_initial_icv_list` records are also used to drive `omp_display_env` and per-device setup.
- Build-time macros from `configure.ac` decide large parts of behavior, especially `LIBGOMP_OFFLOADED_ONLY` and `HAVE_SYNC_BUILTINS`.

## Risks
- Parsing precedence is subtle: host, `_ALL`, `_DEV`, and numbered device overrides must remain consistent with the OpenMP specification.
- Startup side effects are significant because a constructor mutates global runtime state before user code runs.
- Error reporting is mostly immediate `stderr` output via `gomp_error`, so malformed environment values can be noisy but non-fatal in many cases.
- Memory ownership for parsed lists and allocator configuration must stay aligned with destructor cleanup.

## Test/Build Signals
- Strong runtime bootstrap file: constructors/destructors, environment parsing tables, and verbose environment dumping all live here.
- Compile-time branching excludes large host-only portions under `LIBGOMP_OFFLOADED_ONLY`.
- Effective behavior is tightly coupled to configure probes such as sync builtins, stack-size support, affinity support, and target initialization support.
