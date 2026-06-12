# Research: sources/gcc/libgomp/config/nvptx/icv-device.c

## Purpose
Implements device-side OpenMP API entry points that expose or update offload-related internal control variables on NVPTX.

## Important APIs/Data Structures
- Global `volatile struct gomp_offload_icvs GOMP_ADDITIONAL_ICVS`.
- APIs: `omp_set_default_device`, `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_is_initial_device`, `omp_get_device_num`, `omp_get_max_teams`, `omp_set_num_teams`, `omp_get_teams_thread_limit`, `omp_set_teams_thread_limit`.

## Control Flow
- Getters return fields from `GOMP_ADDITIONAL_ICVS` or fixed constants.
- Setters update fields only when the supplied value is non-negative.
- `omp_set_default_device` is intentionally a no-op on device.

## Dependencies
- Includes `libgomp.h`.
- Depends on host-side device initialization populating `GOMP_ADDITIONAL_ICVS`.

## Integration Points
- Used by device-executed OpenMP API calls inside offloaded regions.
- Cooperates with host/plugin code that communicates target ICV values to the device image.

## Risks
- `omp_get_num_devices` returning `0` and `omp_is_initial_device` returning `0` reflect accelerator-only semantics that differ from host behavior.
- The global is `volatile` but not deeply synchronized beyond simple loads/stores.

## Test/Build Signals
- Build signal is successful export of the OpenMP API aliases.
- Runtime signal is correct device-side values inside offloaded code that queries teams and device settings.
