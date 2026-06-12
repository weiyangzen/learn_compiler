# Research: sources/gcc/libgomp/config/gcn/icv-device.c

## Purpose
This file defines device-side OpenMP API entry points for querying and updating selected internal control variables on AMD GCN.

## Important APIs/Data Structures
It exports `omp_set_default_device`, `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_is_initial_device`, `omp_get_device_num`, `omp_get_max_teams`, `omp_set_num_teams`, `omp_get_teams_thread_limit`, and `omp_set_teams_thread_limit`. The backing state is `volatile struct gomp_offload_icvs GOMP_ADDITIONAL_ICVS`.

## Control Flow
Most getters simply read fields from `GOMP_ADDITIONAL_ICVS`; setters update them when the provided value is nonnegative. A few functions return fixed target semantics, such as "accelerator-only" for `omp_is_initial_device`.

## Dependencies
It depends on `libgomp.h` and on host-side device initialization populating `GOMP_ADDITIONAL_ICVS` when the offload image is loaded.

## Integration Points
These entry points form the device-runtime side of the OpenMP API for target regions and are used by compiler-generated code running on GCN.

## Risks
The state is shared and volatile but not deeply synchronized; correctness assumes initialization happens before device code starts observing it. Capability-reporting functions also intentionally return reduced semantics compared with a host runtime.

## Test/Build Signals
Signals include correct team/thread-limit visibility inside target regions and stable alias exports for the OpenMP API.
