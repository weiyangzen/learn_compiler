# Research: sources/gcc/libgomp/config/gcn/target.c

## Purpose
This file implements device-side OpenMP target-region helpers for AMD GCN, including `teams` setup, reverse offload to the host, and a minimal interoperability API surface.

## Important APIs/Data Structures
Major entry points are `GOMP_teams4`, `GOMP_target_ext`, `GOMP_target_data_ext`, `GOMP_target_end_data`, `GOMP_target_update_ext`, `GOMP_target_enter_exit_data`, `omp_pause_resource`, the `omp_get_interop_*` family, and UID/device query helpers. It depends on `struct output` and `struct kernargs_abi` from `libgomp-gcn.h`.

## Control Flow
`GOMP_teams4` computes the active logical team range from launch dimensions, `num_teams` bounds, and device ICVs, updating the LDS-backed team number across multiple hardware passes if necessary. `GOMP_target_ext` only acts in host-fallback mode: it reserves a slot in the output ring buffer, publishes reverse-offload metadata, and spins until the host consumes the request. The data/update entry points are marked unreachable on-device, while the interop helpers mostly return neutral values plus explicit return codes.

## Dependencies
It depends on `libgomp.h`, `libgomp-gcn.h`, builtins such as `__builtin_gcn_dim_size`, `__builtin_gcn_dim_pos`, and `__builtin_gcn_kernarg_ptr`, plus host support that drains the `struct output` queue.

## Integration Points
Compiler-generated target and teams code enters here on the device. Reverse offload integrates with host-side queue consumers via the shared `output` ABI, and team-number reporting ties back to `teams.c`.

## Risks
The reverse-offload path is sensitive to ring-buffer overflow and host/device progress; if the host stops draining, device code spins. Much of the interoperability API is skeletal, so callers expecting rich interop objects will only see placeholder responses.

## Test/Build Signals
Signals include correct activation/deactivation of extra logical teams, working reverse-offload under host fallback, and stable interop return-code behavior on device code paths.
