# Research: sources/gcc/libsanitizer/tsan/tsan_interface.inc

## Purpose
This include file implements the bulk of the basic instrumentation ABI declared in `tsan_interface.h`: ordinary memory read/write hooks, explicit-PC variants, unaligned access helpers, vptr hooks, function-entry hooks, ignore scopes, and range access operations.

## Important APIs/Data Structures
- Scalar access hooks: `__tsan_read1/2/4/8/16` and `__tsan_write1/2/4/8/16`.
- Explicit-PC variants: `__tsan_read*_pc` and `__tsan_write*_pc`.
- Unaligned helpers: `__tsan_unaligned_read*`, `__tsan_unaligned_write*`, plus exported `__sanitizer_unaligned_load/store*`.
- Metadata hooks: `__tsan_vptr_update`, `__tsan_vptr_read`.
- Call-stack hooks: `__tsan_func_entry`, `__tsan_func_exit`.
- Ignore and range hooks: `__tsan_ignore_thread_begin/end`, `__tsan_read_range`, `__tsan_write_range`, and explicit-PC range forms.
- Runtime primitives used throughout: `MemoryAccess`, `MemoryAccess16`, `UnalignedMemoryAccess`, `MemoryAccessRange`, `FuncEntry`, `FuncExit`, `ThreadIgnoreBegin`, `ThreadIgnoreEnd`.

## Control Flow
- Each simple access hook obtains `cur_thread()` and forwards one memory event to the runtime.
- Explicit-PC hooks strip pointer authentication from the supplied PC and mark the access with `kAccessExternalPC`.
- Unaligned helpers use `CALLERPC` and route through `UnalignedMemoryAccess`.
- The `__sanitizer_unaligned_load/store*` helpers wrap native loads/stores with matching TSan notifications for user instrumentation.
- Vptr updates suppress redundant writes when the vtable pointer does not actually change.
- Range helpers collapse bulk operations into one `MemoryAccessRange` call instead of per-byte instrumentation.

## Dependencies
- `sanitizer_ptrauth.h` for PC normalization.
- Public declarations from `tsan_interface.h`.
- Runtime implementation from `tsan_rtl.h`.

## Integration Points
- This file is typically included into the runtime build to keep the repetitive ABI wrappers centralized.
- Compiler-generated instrumentation uses these symbols constantly, so this file sits on the hottest path in the runtime interface layer.
- User instrumentation can call the `__sanitizer_unaligned_*` exports directly.

## Risks
- These wrappers are performance critical; even small extra work in each function would affect every instrumented access.
- The 16-byte and range abstractions trade precision and cost differently than scalar accesses, so changes here can alter false-positive and false-negative behavior.
- Explicit-PC variants must keep PAC stripping correct on supported targets.

## Test/Build Signals
- `ALWAYS_INLINE` and `USED` on some helpers signal that the build relies on exact codegen and symbol retention.
- The separation into `.inc` strongly suggests it is shared by multiple compilation units or build modes, so interface mismatches would surface broadly.

