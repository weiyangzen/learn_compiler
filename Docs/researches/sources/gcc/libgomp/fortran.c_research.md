# Research: sources/gcc/libgomp/fortran.c

## Purpose
`fortran.c` implements the Fortran-facing wrapper layer for `libgomp`. It adapts Fortran calling conventions, integer widths, lock representations, and optional GNU symbol versioning to the underlying C OpenMP runtime.

## Important APIs/Data Structures
- Lock wrappers for OpenMP 3.0 and optionally 2.5: `gomp_init_lock__30`, `gomp_set_lock__30`, `gomp_test_nest_lock__30`, and the `_25` variants under GNU symbol versioning.
- Scalar wrappers such as `omp_set_num_threads_`, `omp_get_schedule_`, `omp_set_default_device_`, `omp_display_env_`, and `omp_control_tool_`.
- Conversion/helper macro `TO_INT(x)` saturates 64-bit Fortran inputs into C `int`.
- Fortran lock argument macros and types come from generated `libgomp_f.h`.

## Control Flow
- The top of the file optionally redirects many wrapper names through hidden internal aliases so the wrappers can bind directly to the C runtime implementation.
- Lock wrappers allocate pointed-to lock storage when the configured Fortran lock kind cannot store the C lock object directly, then delegate to the generic lock routines.
- Most scalar wrappers simply unpack Fortran arguments and call the equivalent C API, with separate `_8_` entry points for 64-bit integer arguments.
- Schedule getters mask off `GFS_MONOTONIC` so older Fortran callers do not observe newer internal flag bits.
- Affinity, interop-string, UID, allocator, and environment-display wrappers handle Fortran string-length conventions explicitly.

## Dependencies
- Depends on `libgomp.h`, generated `libgomp_f.h`, and the full C OpenMP API exported elsewhere in the runtime.
- Symbol version behavior depends on `LIBGOMP_GNU_SYMBOL_VERSIONING`.
- Lock storage strategy depends on generated size/alignment macros such as `OMP_LOCK_DIRECT`.

## Integration Points
- Consumes the ABI sizing decisions computed in `configure.ac`.
- Bridges Fortran modules generated from `omp_lib.h`/`omp_lib.f90` to the C runtime entry points in `icv.c`, `icv-device.c`, lock code, affinity code, and target/interop code.
- Offloaded-only builds exclude some host-only wrappers such as `omp_display_env_`.

## Risks
- This is ABI-sensitive glue: a mismatch between generated lock-kind metadata and actual lock layout will break Fortran callers.
- The wrappers intentionally narrow many values to 32-bit C `int`; saturation avoids overflow UB but can hide caller mistakes.
- Indirectly allocated lock objects add ownership complexity and rely on paired destroy calls.

## Test/Build Signals
- Build output is tightly coupled to generated headers from `configure.ac`.
- Symbol-versioning paths and direct-vs-indirect lock storage are compile-time variants worth testing separately.
- Coverage should include both plain scalar wrappers and lock lifecycle wrappers because they exercise different ABI assumptions.
