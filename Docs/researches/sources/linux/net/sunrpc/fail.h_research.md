# Research: sources/linux/net/sunrpc/fail.h

## Purpose
This header declares SunRPC fault-injection state used by debug and test paths. It is active only when `CONFIG_FAULT_INJECTION` is enabled and provides shared control fields for targeted SunRPC failure behavior.

## Important APIs/Data Structures
- `struct fail_sunrpc_attr` wraps a generic `struct fault_attr` and adds SunRPC-specific boolean controls.
- Fields are `ignore_client_disconnect`, `ignore_server_disconnect`, and `ignore_cache_wait`.
- `extern struct fail_sunrpc_attr fail_sunrpc` exposes the global instance to SunRPC code.

## Control Flow
- The header itself has no runtime control flow.
- When fault injection is enabled, implementation code can call `should_fail(&fail_sunrpc.attr, ...)` and inspect ignore booleans to decide whether to inject or suppress specific failures.
- `debugfs.c` defines the global instance and publishes debugfs controls.

## Dependencies
- Depends on `<linux/fault-inject.h>` for `struct fault_attr`.
- Consumers include cache deferral paths and transport/client/server fault-injection logic elsewhere in SunRPC.

## Integration Points
- `debugfs.c` creates the debugfs files that mutate the booleans declared here.
- `cache.c` uses `fail_sunrpc.ignore_cache_wait` and `fail_sunrpc.attr` to decide whether to force immediate cache deferral.
- Transport disconnect fault paths can use the client/server disconnect ignore booleans.

## Risks
- The declarations are hidden behind `CONFIG_FAULT_INJECTION`; consumers must guard references with compatible config checks.
- These flags can substantially change timing and error behavior, so tests using them should reset state explicitly.
- Adding new fault knobs requires updates in this header, debugfs publication, and all guarded consumers.

## Test/Build Signals
- Build with `CONFIG_FAULT_INJECTION` verifies the structure and extern declaration are visible to consumers.
- Build without fault injection verifies guarded code compiles away cleanly.
- Runtime validation is via the `fail_sunrpc` debugfs directory and targeted injected failures in cache or transport paths.
