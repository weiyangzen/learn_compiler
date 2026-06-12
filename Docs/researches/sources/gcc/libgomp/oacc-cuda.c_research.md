# Research: sources/gcc/libgomp/oacc-cuda.c

## Purpose
Provides the OpenACC CUDA interop surface in libgomp. The file exposes accessors for the current CUDA device, context, and stream, plus a setter for binding a CUDA stream to an OpenACC async queue when the active device plugin supports CUDA hooks.

## Important APIs/Data Structures
- `acc_get_current_cuda_device`
- `acc_get_current_cuda_context`
- `acc_get_cuda_stream`
- `acc_set_cuda_stream`
- `struct goacc_thread`: source of the current bound device and profiling state.
- `gomp_device_descr->openacc.cuda`: plugin-supplied function table with `get_current_device_func`, `get_current_context_func`, `get_stream_func`, and `set_stream_func`.

## Control Flow
- Getter APIs read the current `goacc_thread`, check that a device and the corresponding CUDA callback exist, optionally set up profiling, invoke the plugin callback, then clear profiling state.
- `acc_get_cuda_stream` validates the async value first, looks up an existing async queue without creating one, and passes that queue to the plugin's `get_stream_func`.
- `acc_set_cuda_stream` rejects invalid async IDs and null streams, ensures runtime initialization, creates or finds the target async queue, and calls `set_stream_func` while holding the device async lock.
- `acc_set_cuda_stream` explicitly refuses to remap `acc_async_sync`, because the runtime does not represent that case with an async queue object.

## Dependencies
- `openacc.h` for the public API.
- `oacc-int.h` for async validation, queue lookup helpers, lazy initialization, and profiling macros.
- `libgomp.h` for mutex helpers and debug output.
- `<assert.h>` for the `acc_async_sync` invariant in `acc_set_cuda_stream`.

## Integration Points
- Used by CUDA-aware OpenACC applications and tools that need to interoperate with streams/contexts managed by the accelerator plugin.
- Relies entirely on plugin support; host devices and non-CUDA targets leave these callbacks null, causing getters to return `NULL` and the setter to return `-1`/`0`.
- Shares async queue objects with the broader OpenACC async subsystem in `oacc-async.c`.

## Risks
- Semantics are intentionally partial: `acc_async_sync` cannot be rebound to a CUDA stream.
- Return codes are not uniform across failure modes (`NULL`, `0`, or `-1`), so callers must match the exact API contract.
- Locking around `set_stream_func` assumes the plugin will not reenter code that needs the same async lock.

## Test/Build Signals
- Small glue file with straightforward control flow; most behavior depends on plugin callbacks.
- Host-only builds should verify null-callback behavior.
- Accelerator builds need integration tests that cover queue lookup, stream fetch, and stream rebinding failure for `acc_async_sync`.
