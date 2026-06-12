# Research: sources/gcc/libgomp/oacc-host.c

## Purpose
Defines the built-in OpenACC `acc_device_host` backend. It registers a host `gomp_device_descr` whose operations either execute directly on host memory/host code or act as no-op success paths for operations that do not need true device transport.

## Important APIs/Data Structures
- Static `host_dispatch`: fully populated `struct gomp_device_descr` for the host backend.
- Device hooks such as `host_alloc`, `host_free`, `host_run`, `host_openacc_exec`, and `host_openacc_async_exec`.
- OpenACC async hooks: `host_openacc_async_construct`, `host_openacc_async_test`, `host_openacc_async_synchronize`, `host_openacc_async_serialize`, callback registration, and copy stubs.
- Property hook `host_openacc_get_property`.
- `goacc_host_init`: initializes the device mutex and registers `host_dispatch`.

## Control Flow
- The backend advertises one device, always initializes/finalizes successfully, and reports its capabilities/version without consulting external hardware.
- Host execution hooks cast the target function pointer back to a host function and invoke it directly with host addresses.
- Async support uses a non-null dummy queue pointer (`(struct goacc_asyncqueue *) -1`) so the rest of the runtime can treat host async requests as structurally valid while operations complete immediately.
- Memory copies, synchronize, serialize, and queue callback hooks all succeed trivially because host fallback uses shared memory and direct execution.
- `goacc_host_init` is called during runtime initialization and makes this backend available through `goacc_register`.

## Dependencies
- `libgomp.h` for the device descriptor definition, allocation, mutexes, and version constants.
- `oacc-int.h` for OpenACC declarations.
- `gomp-constants.h` for capability bits and runtime version constants.

## Integration Points
- `oacc-init.c` calls `goacc_host_init` during `goacc_runtime_initialize`, ensuring the host backend exists even when no accelerator plugin is present.
- Host fallback paths in `oacc-parallel.c` and `oacc-mem.c` depend on the host device's shared-memory capability and direct execution hooks.
- Property queries (`acc_get_property*`) for host devices flow into `host_openacc_get_property`.

## Risks
- Async behavior is intentionally degenerate; code that assumes true overlap on the host backend will not get it here.
- Copy hooks are no-ops rather than actual `memcpy` calls because shared-memory paths elsewhere avoid needing them; incorrect routing into these hooks would silently skip data movement.
- The dummy async queue sentinel must remain opaque to callers; dereferencing it would be invalid.

## Test/Build Signals
- Entire backend is self-contained and does not require plugin support.
- Capability bits include shared memory, native execution, and OpenACC 2.0 support, which are important signals for higher-level fallback logic.
- Regression coverage should include host-only OpenACC execution, async API behavior, and property queries.
