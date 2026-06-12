# Research: sources/gcc/libgomp/config/nvptx/target.c

## Purpose
Implements NVPTX device-side handling for OpenMP `teams`, reverse offload to the host, and device-side stubs for target/interop APIs.

## Important APIs/Data Structures
- Global `volatile struct rev_offload *GOMP_REV_OFFLOAD_VAR`.
- `GOMP_teams4` drives the OpenMP `teams` construct on device.
- `GOMP_target_ext` triggers reverse offload back to the host.
- Several `GOMP_target_*` entry points are marked unreachable on device.
- Interop query APIs return conservative device-side status.

## Control Flow
- `GOMP_teams4` reads hardware block counts and either initializes the first teams invocation or advances a virtual team number across multiple passes when more logical teams are requested than resident blocks.
- It optionally updates `thread_limit_var` in the current ICV.
- `GOMP_target_ext` only acts for `GOMP_DEVICE_HOST_FALLBACK` and a non-null reverse-offload descriptor; it serializes access with a static mutex, fills the shared descriptor, stores the function pointer with system-scope release semantics, then spins until the host clears it.
- `GOMP_target_data_ext`, `GOMP_target_end_data`, `GOMP_target_update_ext`, and `GOMP_target_enter_exit_data` are unreachable because the device is not expected to service those operations directly.
- Interop getters validate the property range and return error codes such as `omp_irc_out_of_range`, `omp_irc_empty`, or `omp_irc_other`.

## Dependencies
- Includes `libgomp.h`, `libgomp-nvptx.h`, and `<limits.h>`.
- Uses `gomp_mutex_lock`, PTX memory-ordering instructions, and global ICV state.

## Integration Points
- Bridges device execution with host-side reverse-offload support in the NVPTX plugin.
- Supplies device implementations for OpenMP 5.x interop and teams-related APIs.

## Risks
- Reverse offload depends on precise host/device agreement on memory ordering and `struct rev_offload` layout.
- Static mutex serialization can become a bottleneck if many device threads attempt host fallback.
- Several APIs deliberately call `__builtin_unreachable`, so accidental invocation would be catastrophic.

## Test/Build Signals
- Build signal is support for PTX inline assembly variants gated by `__PTX_SM__`.
- Runtime signal comes from reverse-offload tests, device `teams` tests, and device-side interop API queries.
