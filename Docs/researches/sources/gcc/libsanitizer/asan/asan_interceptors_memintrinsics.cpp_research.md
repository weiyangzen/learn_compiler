# Research: sources/gcc/libsanitizer/asan/asan_interceptors_memintrinsics.cpp

## Purpose
Provides ASan-aware implementations of `memcpy`, `memmove`, and `memset`, both as explicit runtime entry points (`__asan_mem*`) and, depending on platform, as libc interceptors. This is the minimal interception layer that still exists even on Fuchsia where the broader libc interposition machinery is disabled.

## Important APIs/data structures
- `__asan_memcpy`, `__asan_memmove`, `__asan_memset`: exported runtime functions listed in `asan_interface.inc`.
- `ASAN_MEMCPY_IMPL`, `ASAN_MEMMOVE_IMPL`, `ASAN_MEMSET_IMPL`: macro implementations that perform shadow checks and delegate to `REAL(...)`.
- `replace_intrin_cached`: global state from `asan_internal.h` deciding whether fast replacement logic is active.
- `ASAN_READ_RANGE`, `ASAN_WRITE_RANGE`, `CHECK_RANGES_OVERLAP`: validation macros from `asan_interceptors_memintrinsics.h`.

## Control flow
Each wrapper follows the same pattern: if ASan’s intrinsic replacement mode is active, validate the source/destination ranges and optionally overlap constraints, then call the real libc routine; if ASan is not yet initialized, fall back to `internal_mem*` helpers to avoid recursion during runtime bootstrap; otherwise call the real function normally. On Fuchsia, the file exports aliases named `memcpy`, `memmove`, and `memset` directly. On other platforms it configures `COMMON_INTERCEPTOR_MEM*` macros and includes `sanitizer_common_interceptors_memintrinsics.inc` to materialize standard interposed entry points.

## Dependencies
- ASan interceptor headers, reporting, stack trace helpers, and suppression logic.
- `interception` real-function machinery.
- `sanitizer_common` generated memintrinsic interceptor include on non-Fuchsia targets.

## Integration points
- Used by compiler-emitted `__asan_mem*` calls and by libc interception paths.
- Shares suppression and reporting behavior with the main interceptor stack.
- Critical during early initialization because `printf`/logging internals may call `memcpy` before full runtime init.

## Risks
- Recursive initialization hazards are explicit; a wrong fallback path would deadlock or crash during startup.
- `memcpy(to == from)` is treated specially to avoid historical false positives.
- Overlap detection is only applied to APIs whose semantics require it, so misuse of similar routines outside this set depends on other interceptors.

## Test/build signals
- Presence of direct aliases on Fuchsia signals standalone coverage expectations there.
- The file’s comment references a historical LLVM bug around initialization-time `memcpy`, indicating regression sensitivity.
- Build integration depends on generated `sanitizer_common_interceptors_memintrinsics.inc`.
