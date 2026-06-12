# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan.cpp

## Purpose
`dfsan.cpp` is the core DataFlowSanitizer runtime implementation. It defines the public `dfsan_*` entry points, the compiler-emitted `__dfsan_*` helpers, TLS storage for argument/return labels and origins, shadow/origin memory initialization, origin-chain reporting, taint callback dispatch, and runtime startup.

## Important APIs/Data Structures
- `__dfsan_arg_tls`, `__dfsan_retval_tls`, `__dfsan_arg_origin_tls`, and `__dfsan_retval_origin_tls` are the ABI storage used by instrumented code to pass labels and origins.
- `dfsan_label` values are byte labels unioned with bitwise OR by `dfsan_union()` and `__dfsan_union_load()`.
- `dfsan_origin` values are managed through `Origin`, `StackDepot`, and `ChainedOriginDepot` to describe where tainted values were created or stored.
- Public taint APIs include `dfsan_set_label()`, `dfsan_add_label()`, `dfsan_read_label()`, `dfsan_set_label_origin()`, `dfsan_read_origin_of_first_taint()`, `dfsan_flush()`, and origin trace printers.
- Compiler helpers include `__dfsan_load_label_and_origin()`, `__dfsan_chain_origin()`, `__dfsan_maybe_store_origin()`, `__dfsan_mem_shadow_origin_transfer()`, and conditional/reaches-function callbacks.
- Runtime globals `dfsan_inited`, `dfsan_init_is_running`, and `flags_data` coordinate initialization and option parsing.

## Control Flow
Initialization enters through the preinit-array `DFsanInit()` hook or explicit `dfsan_init()`. It sets the sanitizer tool name, initializes flags from `DFSAN_OPTIONS`, checks ASLR, initializes platform state, maps/protects shadow and origin regions with `InitShadowWithReExec()`, installs interceptors, initializes thread-specific data, initializes the allocator, creates the main `DFsanThread`, and marks DFSan initialized.

Label-setting operations map application memory to shadow with `shadow_for()`. Nonzero labels are written directly, while zero labels may release or clear shadow and origin pages to avoid unnecessary resident memory. Memory-copy helpers first copy shadow bytes and, when origin tracking is enabled, transfer origins through `MoveOrigin()` using forward or reverse order depending on overlap.

Origin tracking creates a chain at taint creation or memory stores by capturing the caller stack, inserting stack traces in `StackDepot`, and inserting `(stack_id, previous_origin)` pairs in the chained-origin depot. Reporting walks that chain, formats stack traces, and warns when origin tracking is off, no taint is present, or an origin id cannot be resolved.

## Dependencies
- Private DFSan headers: `dfsan.h`, `dfsan_chained_origin_depot.h`, `dfsan_flags.h`, `dfsan_origin.h`, and `dfsan_thread.h`.
- Sanitizer common services for flags, reports, mmap, stack traces, atomics, file output, and process re-exec.
- `dfsan_platform.h` memory-layout macros for `MEM_TO_SHADOW`, `MEM_TO_ORIGIN`, and region checks.
- Linux `personality()` support for retrying initialization with ASLR disabled when the virtual address layout is incompatible.

## Integration Points
- The LLVM DFSan instrumentation pass emits calls to the `__dfsan_*` functions and assumes the TLS sizes and argument-origin layout match this file.
- `dfsan_custom.cpp` and interceptors call the public/private label and origin transfer APIs to preserve taint through libc and runtime operations.
- `dfsan_thread.cpp` supplies current-thread state for fast stack unwinding and signal-handler checks.
- `dfsan_allocator.cpp` uses `dfsan_copy_memory()` and label clearing behavior to keep heap allocations consistent with shadow/origin state.

## Risks
- TLS constants must stay synchronized with the LLVM instrumentation pass; mismatch corrupts argument and return labels.
- Memory-layout constants must be compatible with platform virtual address limits and allocator ranges; failure leads to fatal startup errors or re-exec.
- Origin tracking is intentionally skipped in signal handlers because `StackDepot` is not async-signal-safe, so signal-time flows can have truncated history.
- Origin transfer is 4-byte aligned; unaligned boundaries can overwrite neighboring origin slots because four application bytes share one origin.
- `dfsan_flush()` remaps all shadow/origin regions, so callers must treat it as a global taint reset.

## Test/Build Signals
- Built as part of the DFSan compiler-rt runtime on supported 64-bit Linux targets.
- Startup failures print fatal messages about non-PIE code, unavailable shadow memory, or incompatible mappings; verbose mode prints mapping ranges.
- `DFSAN_OPTIONS=help=1` exercises common and DFSan-specific flag registration.
- Runtime checks include `CHECK(MEM_IS_SHADOW(...))`, layout sanity checks, origin invariant diagnostics, and callback behavior in signal handlers.
