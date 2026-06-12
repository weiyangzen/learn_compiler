# Research: sources/gcc/libgomp/oacc-int.h

## Purpose
Declares libgomp's internal OpenACC ABI and private runtime interfaces. It defines the per-thread OpenACC state object, thread accessor strategy, async/profiling helper contracts, and shared helper macros used across the OpenACC runtime implementation.

## Important APIs/Data Structures
- `struct goacc_thread`: per-thread OpenACC state containing base/current devices, saved host-fallback binding, mapped-data stack, profiling pointers, callback-enable flag, linked-list link, and target TLS pointer.
- `goacc_thread()`: inline accessor that resolves TLS storage using AMDGCN dummy behavior, compiler TLS, or `pthread_getspecific`.
- Runtime lifecycle declarations: `goacc_register`, `goacc_attach_host_thread_to_device`, `goacc_runtime_initialize`, `goacc_lazy_initialize`, `goacc_host_init`.
- Async helpers: `goacc_wait`, `goacc_init_asyncqueues`, `goacc_fini_asyncqueues`, `goacc_async_free`, `get_goacc_asyncqueue`, `lookup_goacc_asyncqueue`.
- Async validation helpers: `async_valid_stream_id_p`, `async_valid_p`, `async_synchronous_p`.
- Profiling state and macros: `goacc_prof_enabled`, `GOACC_PROF_ENABLED`, `GOACC_PROFILING_DISPATCH_P`, `GOACC_PROFILING_SETUP_P`, plus declarations for profiling setup/dispatch helpers.

## Control Flow
- The header itself is declarative, but its macros encode the common fast path: check the global profiling flag with acquire semantics before paying setup/dispatch costs.
- Async helpers classify `acc_async_noval`, `acc_async_sync`, and nonnegative stream IDs so call sites can route synchronous vs asynchronous work consistently.
- `goacc_thread()` abstracts platform-specific TLS lookup so the rest of the runtime treats thread state uniformly.

## Dependencies
- Includes `openacc.h` for public OpenACC types.
- Includes `config.h`, `acc_prof.h`, and standard headers for booleans, varargs, and size types.
- Refers to libgomp types such as `struct gomp_device_descr`, `struct target_mem_desc`, and `struct goacc_asyncqueue` that are defined elsewhere.

## Integration Points
- Included by all major OpenACC implementation files in this subset.
- Exposes symbols that the compiler and plugins depend on as part of the GNU OpenACC ABI, distinguished by `GOACC` vs `goacc` naming.
- `oacc-plugin.h` re-exports selected pieces from here for plugin consumption.

## Risks
- The header mixes ABI-level and private declarations; changing layout or signatures can break compiler-generated code or plugins.
- The `goacc_thread` struct layout is effectively shared across many runtime components, so field additions or reorderings have broad impact.
- Profiling macros assume the common case is disabled and optimize for that; subtle memory-ordering changes could affect callback visibility.

## Test/Build Signals
- Has multiple TLS implementations selected at compile time, including a special AMDGCN stub path.
- Uses hidden visibility pragmas when supported, signaling that many declarations are internal to libgomp even if widely shared within it.
