# Research: sources/gcc/libgomp/affinity.c

## Purpose
This is the generic stub implementation for CPU affinity and OpenMP place queries on targets that do not provide a real backend.

## Important APIs/Data Structures
It defines the full affinity surface area expected by the rest of libgomp: initialization helpers, place-list allocation/manipulation helpers, `omp_get_place_num_procs`, `omp_get_place_proc_ids`, and `gomp_display_affinity_place`.

## Control Flow
Most entry points either do nothing, return `false`/`0`, or emit `gomp_error` when the caller asks for unsupported affinity functionality. The only user-visible fallback is place formatting, which prints `0` or `0-N` based on `gomp_available_cpus`.

## Dependencies
The file depends on libgomp global state and on `gomp_display_string` from `affinity-fmt.c`, but intentionally avoids any OS affinity API.

## Integration Points
Platform-specific files such as `config/linux/affinity.c` include or replace this interface. The formatter in `affinity-fmt.c` still calls into this file on unsupported platforms, so the stub keeps the API contract intact.

## Risks
The main risk is silent capability loss: callers can link successfully but receive no real affinity control. Returning empty place information may also mask configuration issues until runtime behavior is inspected.

## Test/Build Signals
A target using this file should build without pthread affinity support and should report unsupported affinity operations cleanly. OpenMP place-query APIs returning zero or no IDs are expected signals here.
