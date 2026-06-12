# Research: sources/gcc/libgomp/acc_prof.h

## Purpose
This public header defines libgomp’s implementation of the OpenACC profiling interface. It exposes event enums, callback signatures, metadata record layouts, API-query hooks, and library registration entrypoints for profiling tools.

## Important APIs/data structures
- Event enum `acc_event_t` covering device init/shutdown, data movement, enqueue, wait, and compute events.
- ABI-sized typedefs `_acc_prof_ssize_t`, `_acc_prof_size_t`, `_acc_prof_int_t`.
- Metadata structs `acc_prof_info`, `acc_data_event_info`, `acc_launch_event_info`, `acc_other_event_info`, union `acc_event_info`, and `acc_api_info`.
- Version macro `_ACC_PROF_INFO_VERSION 201711`.
- `valid_bytes` helper macros such as `_ACC_PROF_VALID_BYTES_STRUCT`.
- Registration/query APIs: `acc_prof_register`, `acc_prof_unregister`, `acc_prof_lookup`, `acc_register_library`.
- Callback type `acc_prof_callback`.

## Control flow
As a header it defines interface shape rather than code flow. The intended runtime flow is: a profiling tool registers callbacks per event, libgomp populates the relevant `acc_prof_info` plus event/API-specific payloads, and invokes callbacks. `valid_bytes` fields let providers evolve structs without requiring consumers to assume full `sizeof` coverage.

## Dependencies
- Includes `<openacc.h>` because the profiling interface reuses `acc_device_t`.
- Uses `__GOACC_NOTHROW` annotations supplied elsewhere in libgomp headers.
- C/C++ compatibility via `extern "C"`.

## Integration points
- Public API boundary between libgomp’s OpenACC runtime and external profiling tools.
- Installed by libgomp build rules as a public header.
- Consumed by both runtime internals and external tooling/plugins.

## Risks
- Public ABI file: field order, enum values, and `valid_bytes` semantics must remain stable.
- Tool callbacks are intentionally not `nothrow`, so runtime code invoking them must tolerate arbitrary behavior.
- The interface assumes data-model sizes exactly as documented for 32-bit and 64-bit binaries.

## Test/build signals
- Copyright range through 2026 suggests active maintenance.
- Installed as part of `nodist_libsubinclude_HEADERS`, making ABI compatibility a release concern.
- Validation likely comes from OpenACC profiling tests and tool integration rather than standalone header tests.
