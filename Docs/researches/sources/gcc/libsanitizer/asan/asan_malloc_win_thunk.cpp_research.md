# Research: sources/gcc/libsanitizer/asan/asan_malloc_win_thunk.cpp

## Purpose
Provides static-runtime CRT thunk definitions for Windows builds that link the C runtime statically (`/MT`, `/MTd`). Instead of implementing allocation logic locally, these thunks forward CRT entry points to ASan’s exported allocation symbols in the shared runtime.

## Important APIs/data structures
- Forwarded allocation APIs: `_msize`, `free`, `malloc`, `calloc`, `realloc`, `_recalloc`, plus `_base`/`_dbg` variants.
- Imported targets: `__asan_msize`, `__asan_free`, `__asan_malloc`, `__asan_calloc`, `__asan_realloc`, `__asan_recalloc`.
- Minimal debug CRT stubs such as `_CrtSetBreakAlloc`, `_CrtCheckMemory`, `_CrtIsValidHeapPointer`, `_CrtDumpMemoryLeaks`.
- Global debug variables `_crtDbgFlag`, `_crtBreakAlloc`, `_pfnDumpClient`.

## Control flow
Every CRT allocation thunk is marked `noinline` and forwards directly to the imported ASan symbol, preserving user-visible stack frames. `_expand` returns `nullptr` intentionally rather than attempting in-place growth. Debug CRT functions largely become no-ops or conservative answers, with `_CrtIsValidHeapPointer` delegating to `__sanitizer_get_ownership` to check whether a block belongs to ASan.

## Dependencies
- Built only when `SANITIZER_STATIC_RUNTIME_THUNK` is defined.
- Depends on exported allocator symbols from `asan_malloc_win.cpp`.
- Uses `sanitizer_allocator_interface.h` for ownership queries.

## Integration points
- Complements `asan_malloc_win.cpp` by making statically linked CRT code land in the same ASan allocator implementation.
- Bridges debug-CRT expectations enough for programs to link even though most debug heap semantics are intentionally unsupported.

## Risks
- The file intentionally stubs many CRT debug APIs; tools expecting full CRT diagnostics will get incomplete behavior.
- Comments note upstream additions that conflict with `ucrtbased`, which is a maintenance hazard for future symbol coverage.
- Works only if the corresponding imported `__asan_*` exports are present and linked correctly.

## Test/build signals
- Build-time activation only under `SANITIZER_STATIC_RUNTIME_THUNK` is the main signal.
- Successful linking of `/MT` and `/MTd` ASan binaries is the operational validation for this file.
