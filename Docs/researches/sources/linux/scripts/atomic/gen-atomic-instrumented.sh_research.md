# Research: sources/linux/scripts/atomic/gen-atomic-instrumented.sh

## Purpose

`gen-atomic-instrumented.sh` generates `include/linux/atomic/atomic-instrumented.h`, the public atomic API wrappers that add instrumentation barriers and access annotations before calling the raw atomic operations.

## Important APIs and Data Structures

- Sources `atomic-tbl.sh` for table metadata and signature rendering.
- `gen_param_check()` maps parameter descriptor types to `instrument_atomic_read()`, `instrument_atomic_write()`, `instrument_atomic_read_write()`, or `instrument_read_write()`.
- `gen_params_checks()` adds KCSAN ordering barriers such as `kcsan_release()` and `kcsan_mb()` when required.
- `gen_proto_order_variant()` emits `static __always_inline` wrappers for table-driven atomic operations.
- `gen_xchg()` emits macro wrappers for xchg/cmpxchg/try_cmpxchg families, including local and sync variants.

## Control Flow

The script prints a generated-file prologue, includes build, compiler, and instrumentation headers, then iterates through `atomics.tbl` for `atomic`, `atomic64`, and `atomic_long`. Each table row becomes one or more public memory-order variants. The wrappers run instrumentation checks, then call the matching `raw_*` operation.

After table-driven operations, explicit loops generate macros for xchg/cmpxchg/try_cmpxchg variants with full, acquire, release, and relaxed suffixes, plus local and sync forms where only the unsuffixed operation is emitted.

## Dependencies

It depends on `atomic-tbl.sh`, `atomics.tbl`, raw atomic headers, and kernel instrumentation APIs from `<linux/instrumented.h>`. Generated code assumes KCSAN barrier helpers, `typeof`, statement expressions, and `__always_inline` are available in the kernel build environment.

## Integration Points

The generated header is a major include point for normal kernel atomic operations. It sits above `raw_atomic*` APIs and below callers, making it the point where KASAN/KCSAN-style instrumentation observes atomic memory accesses.

## Risks

Instrumentation type selection must match operation semantics; read-modify-write operations need both read and write annotations while stores should not be over-modeled. KCSAN barrier insertion is tied to memory-order metadata and can hide or create false race reports if wrong. Macro wrappers for xchg-style operations must preserve single evaluation of pointer arguments.

## Test and Build Signals

Signals include successful regeneration of `atomic-instrumented.h`, clean builds with KASAN/KCSAN enabled, no unexpected noinstr use of instrumented wrappers, and concurrency tests continuing to pass for full, acquire, release, relaxed, and local cmpxchg paths.
