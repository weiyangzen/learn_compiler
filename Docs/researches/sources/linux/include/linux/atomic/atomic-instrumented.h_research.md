# Research: sources/linux/include/linux/atomic/atomic-instrumented.h

## Purpose

`atomic-instrumented.h` is a generated public atomic API layer that wraps raw atomic operations with explicit instrumentation for memory debugging and concurrency checking. It is the normal include-side interface for `atomic_t`, `atomic64_t`, `atomic_long_t`, and untyped exchange/compare-exchange helpers when instrumentation is allowed. The file directs `noinstr` users to the corresponding `raw_atomic*()` operations instead.

## Important APIs and Data Structures

The file exports inline wrappers for the standard `atomic_t` API: `atomic_read`, `atomic_set`, add/sub/inc/dec operations, returning and fetching variants, bitwise update variants, `atomic_xchg`, `atomic_cmpxchg`, `atomic_try_cmpxchg`, and conditional helpers such as `atomic_add_unless`, `atomic_inc_not_zero`, and `atomic_dec_if_positive`.

The same generated pattern is repeated for `atomic64_t` and `atomic_long_t`, using `s64` and `long` values respectively. The tail of the file also wraps generic untyped macros such as `xchg`, `cmpxchg`, `try_cmpxchg`, 64-bit and 128-bit compare-exchange variants, local variants, and sync variants. The primary data structures are the atomic types supplied by lower headers; this file does not define their storage layout.

## Control Flow

Each wrapper first records the intended memory access through instrumentation helpers and then calls the matching `raw_*` primitive. Read-only APIs call `instrument_atomic_read()`, write-only APIs call `instrument_atomic_write()`, and read-modify-write APIs call `instrument_atomic_read_write()`. `try_cmpxchg*()` wrappers also instrument the caller's expected-value pointer with `instrument_read_write()`.

Memory-ordering variants add KCSAN annotations before the raw operation where needed. Full-ordering APIs call `kcsan_mb()`, release APIs call `kcsan_release()`, acquire and relaxed APIs generally rely on the raw primitive's ordering while still recording the atomic memory access. Macro wrappers use GNU statement expressions to evaluate pointer arguments once, instrument the resolved pointer, and dispatch to `raw_xchg*()` or `raw_cmpxchg*()`.

## Dependencies

The header includes `<linux/build_bug.h>`, `<linux/compiler.h>`, and `<linux/instrumented.h>`. It depends on lower atomic headers for `atomic_t`, `atomic64_t`, `atomic_long_t`, the complete `raw_atomic*`, `raw_atomic64*`, `raw_atomic_long*`, `raw_xchg*`, and `raw_cmpxchg*` families, plus KCSAN helpers such as `kcsan_mb()` and `kcsan_release()`.

The generated source is operationally tied to `scripts/atomic/gen-atomic-instrumented.sh`; maintainers should change the generator rather than editing this header directly.

## Integration Points

This file sits between normal kernel callers and the raw architecture/generic atomic implementation. It is the instrumentation-aware facade consumed by most kernel code that includes the atomic API. It integrates with KASAN/KCSAN-style checking through the `instrument_*()` hooks while preserving the raw API's memory-ordering variants and return semantics.

The `atomic_long_*()` wrappers integrate with `atomic-long.h`, whose raw helpers choose `atomic64_t` or `atomic_t` according to word size. The untyped macro wrappers integrate with architecture-provided exchange and compare-exchange primitives.

## Risks

The main risk is using these wrappers from `noinstr` code, where instrumentation callbacks can violate tracing and entry-code constraints. Another risk is argument side effects in macro-style APIs; the file mitigates pointer double evaluation, but value arguments still follow macro call rules.

Correctness also depends on matching instrumentation access width to the object type. A missing raw primitive, wrong raw ordering, or mismatched pointer type in compare-exchange paths would be exposed through many public atomic APIs. Because the file is generated, manual fixes would be fragile and likely overwritten.

## Test and Build Signals

Build signals include successful compilation of kernel configurations that enable atomic instrumentation consumers and architectures that provide the required raw atomic primitives. Static warnings around pointer types in `cmpxchg` or `try_cmpxchg` call sites are useful signals.

Runtime signals come from KASAN/KCSAN and concurrency tests that exercise atomic reads, writes, read-modify-write operations, compare-exchange failure paths, and 32-bit versus 64-bit `atomic_long_t` behavior. No build or test was run for this report; it is based on static inspection of the listed header.
