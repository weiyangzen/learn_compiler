# Research: sources/linux/scripts/atomic/gen-atomic-fallback.sh

## Purpose

`gen-atomic-fallback.sh` generates `include/linux/atomic/atomic-arch-fallback.h`, the raw atomic fallback layer that maps `raw_*` operations to architecture-provided `arch_*` implementations or generic fallback templates.

## Important APIs and Data Structures

- Sources `atomic-tbl.sh` for metadata, signatures, and kerneldoc generation.
- Fallback emitters include `gen_template_fallback()`, `gen_order_fallback()`, `gen_proto_fallback()`, `gen_proto_order_variant()`, and `gen_proto_order_variants()`.
- Special operation helpers include `gen_xchg_fallbacks()`, `gen_xchg_order_fallback()`, `gen_try_cmpxchg_fallback()`, `gen_try_cmpxchg_order_fallbacks()`, and `gen_def_and_try_cmpxchg_fallback()`.
- Generated output uses `raw_atomic*`, `raw_atomic64*`, `raw_xchg*`, `raw_cmpxchg*`, and `raw_try_cmpxchg*` names.

## Control Flow

The script prints a generated-file prologue and include guard, emits xchg/cmpxchg fallback macro families, emits try-cmpxchg wrappers, and then iterates over each non-comment `atomics.tbl` row twice: once for `atomic`/`int`, then after optional generic atomic64 include for `atomic64`/`s64`.

For each table row, `gen_proto_order_variant()` chooses a concrete `arch_*` implementation when present, uses relaxed or full variants to synthesize other memory orders when legal, or sources a fallback template. If no implementation or template can define a mandatory operation, it emits a compile-time `#error`.

## Dependencies

The script depends on `atomics.tbl`, `atomic-tbl.sh`, fallback templates under `scripts/atomic/fallbacks`, and generated C helpers such as `__atomic_op_acquire`, `__atomic_op_release`, and `__atomic_op_fence`. The output expects architecture atomic headers to define selected `arch_*` symbols and may include `<asm-generic/atomic64.h>` under `CONFIG_GENERIC_ATOMIC64`.

## Integration Points

`gen-atomics.sh` invokes this script and writes its output to `include/linux/atomic/atomic-arch-fallback.h`. Architecture code includes or is included by the atomic stack so the generated raw layer mediates between architecture operations and instrumented public APIs.

## Risks

Memory-order fallback rules are correctness-critical: relaxed, acquire, release, and full operations must not be substituted in a way that weakens ordering. Missing templates or architecture macros become either compile-time errors or external not-implemented stubs for xchg-style operations. Macro-based try-cmpxchg wrappers evaluate pointer arguments carefully, so changing temporary handling could introduce double evaluation or type bugs.

## Test and Build Signals

Signals include regenerating the header without shell errors, stable trailing SHA1 comment from `gen-atomics.sh`, successful kernel builds for architectures with minimal and rich atomic definitions, and atomic/KCSAN tests that exercise acquire/release/relaxed and cmpxchg fallback behavior.
