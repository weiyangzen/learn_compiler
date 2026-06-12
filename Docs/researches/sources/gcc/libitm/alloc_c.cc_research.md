# Research: sources/gcc/libitm/alloc_c.cc

## Purpose
Exports the C ABI allocation wrappers that transactionalized C code uses instead of calling `malloc`, `calloc`, or `free` directly. The file is intentionally thin and delegates all deferred semantics to `gtm_thread` allocation logging.

## Important APIs/Data Structures
Defines `_ITM_malloc`, `_ITM_calloc`, `_ITM_free`, and `_ITM_dropReferences`. These functions use `gtm_thr()` to reach the current transaction and then call `record_allocation` or `forget_allocation` with the plain C `free` callback.

## Control Flow
`_ITM_malloc` and `_ITM_calloc` perform the underlying allocation immediately and log the result only if the allocation succeeded. `_ITM_free` never frees immediately inside the transaction; it records a deferred free action, while `_ITM_dropReferences` unconditionally aborts execution with `GTM_fatal` because the ABI semantics are considered unsupported.

## Dependencies
Includes `libitm_i.h`, depends on the TLS accessor `gtm_thr()`, and on the allocation log methods implemented in `alloc.cc`. It also depends on the C allocator functions from libc.

## Integration Points
The wrappers are user-facing ABI entry points and therefore are part of the compiler/runtime contract for instrumented C code. Transaction end handling in `beginend.cc` is what makes the deferred allocation log observed here take effect.

## Risks
The unsupported `_ITM_dropReferences` entry point is a compatibility risk if a compiler or test suite expects the ABI feature to exist. Also, these wrappers assume they are called with a valid current transaction; misuse outside transactional context would shift the failure into TLS or allocation-log code.

## Test/Build Signals
Tests should cover commit/abort behavior for `malloc`/`calloc`/`free` inside transactions and should verify that `_ITM_dropReferences` fails deterministically. Build-wise, this file is simple; most failures here come from missing symbols in `alloc.cc` or TLS support.
