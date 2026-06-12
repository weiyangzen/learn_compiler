# Research: sources/gcc/libitm/config/generic/tls.cc

## Purpose
Implements the fallback thread-local storage object and stack-bottom masking helper used when the target does not provide specialized TLS accessors. It is part of the generic portability layer for per-thread transaction state.

## Important APIs/Data Structures
Defines the `__thread gtm_thread_tls _gtm_thr_tls` object when architecture-specific fast TLS is unavailable, and defines `mask_stack_bottom(gtm_thread *tx)`. The helper uses `__builtin_dwarf_cfa()` to approximate a safe lower stack bound for filtering transactional memory updates.

## Control Flow
The TLS object is statically allocated per thread. `mask_stack_bottom` is intentionally `noinline` and computes a bottom pointer as `CFA - 256`, providing a conservative range used by stack-masking logic during undo/redo handling.

## Dependencies
Includes `libitm_i.h` and pairs with declarations and inline accessors in `config/generic/tls.h`. Higher-level runtime code in `beginend.cc` and memory masking logic depend on these definitions when no target override is present.

## Integration Points
This file integrates target selection macros with generic TLS fallback behavior. The computed stack bounds are used to avoid treating libitm’s own stack traffic as user memory updates during transactional rollback/redo paths.

## Risks
The `-256` adjustment is explicitly heuristic, so future call-depth or helper-function changes could make the masked range too small or too conservative. TLS fallback is also slower than specialized target accessors, so performance-sensitive targets may rely on overriding it.

## Test/Build Signals
Behavioral signals come from rollback tests involving stack-resident objects and from targets that intentionally use generic TLS rather than x86 glibc fast slots. Build failures are usually macro-selection problems rather than code errors here.
