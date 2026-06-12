# Research: sources/linux/include/linux/atomic/atomic-arch-fallback.h

## Purpose

`atomic-arch-fallback.h` is a generated Linux kernel header that builds the raw atomic API from architecture-provided primitives. It is emitted by `scripts/atomic/gen-atomic-fallback.sh` and explicitly warns that it should not be modified directly. Its job is to normalize architecture support into a complete set of `raw_*`, `raw_atomic_*`, and `raw_atomic64_*` operations with consistent relaxed, acquire, release, and full-ordering variants.

The file is part of the low-level atomic stack rather than an implementation of one specific architecture. It prefers `arch_*` operations when they exist, synthesizes missing ordering variants with fence helpers when only relaxed forms exist, and falls back to more primitive operations such as `cmpxchg`, `xchg`, add/sub wrappers, or compare-exchange loops when specialized helpers are absent. The wrappers are documented as safe for `noinstr` code, while higher-level code is expected to prefer the non-raw `atomic_*` interfaces.

## Important APIs and Data Structures

The public surface defined here is composed almost entirely of macros and `static __always_inline` functions.

Key generic exchange and compare-exchange macro families:

- `raw_xchg`, `raw_xchg_acquire`, `raw_xchg_release`, `raw_xchg_relaxed`
- `raw_cmpxchg`, `raw_cmpxchg_acquire`, `raw_cmpxchg_release`, `raw_cmpxchg_relaxed`
- `raw_cmpxchg64` and `raw_cmpxchg128` variants with the same ordering suffixes
- `raw_try_cmpxchg`, `raw_try_cmpxchg64`, `raw_try_cmpxchg128` variants
- Local and sync forms: `raw_cmpxchg_local`, `raw_try_cmpxchg_local`, `raw_cmpxchg64_local`, `raw_try_cmpxchg64_local`, `raw_cmpxchg128_local`, `raw_try_cmpxchg128_local`, `raw_sync_cmpxchg`, and `raw_sync_try_cmpxchg`

The `atomic_t` API includes raw load/store, arithmetic, bitwise, exchange, compare-exchange, and conditional update helpers:

- `raw_atomic_read`, `raw_atomic_read_acquire`
- `raw_atomic_set`, `raw_atomic_set_release`
- `raw_atomic_add`, `raw_atomic_sub`, `raw_atomic_inc`, `raw_atomic_dec`
- return-new-value forms such as `raw_atomic_add_return*`, `raw_atomic_sub_return*`, `raw_atomic_inc_return*`, and `raw_atomic_dec_return*`
- fetch-old-value forms such as `raw_atomic_fetch_add*`, `raw_atomic_fetch_sub*`, `raw_atomic_fetch_inc*`, `raw_atomic_fetch_dec*`
- bitwise forms: `raw_atomic_and`, `raw_atomic_andnot`, `raw_atomic_or`, `raw_atomic_xor`, plus `raw_atomic_fetch_*` variants
- `raw_atomic_xchg*`, `raw_atomic_cmpxchg*`, and `raw_atomic_try_cmpxchg*`
- boolean/conditional helpers such as `raw_atomic_sub_and_test`, `raw_atomic_dec_and_test`, `raw_atomic_inc_and_test`, `raw_atomic_add_negative*`, `raw_atomic_fetch_add_unless`, `raw_atomic_add_unless`, `raw_atomic_inc_not_zero`, `raw_atomic_inc_unless_negative`, `raw_atomic_dec_unless_positive`, and `raw_atomic_dec_if_positive`

The `atomic64_t` API mirrors the `atomic_t` API with `s64` values and `raw_atomic64_*` names. When `CONFIG_GENERIC_ATOMIC64` is enabled, the file includes `<asm-generic/atomic64.h>` before defining the raw 64-bit wrappers, allowing generic 64-bit atomic support to supply the required `arch_atomic64_*` operations.

The main data structures referenced are `atomic_t` and `atomic64_t`, both assumed to expose a `counter` field for fallback paths that operate through `raw_xchg`, `raw_cmpxchg`, `smp_load_acquire`, or `smp_store_release`. The wrappers also use `bool`, `s64`, and GNU C `typeof` in macro fallback implementations.

## Control Flow

The file follows a repeated fallback decision tree:

1. If the exact architecture operation exists, call or alias it directly.
2. If only a relaxed architecture operation exists, synthesize stronger ordering by placing fence helpers around or after the relaxed operation.
3. If a stronger architecture operation exists where a weaker one is requested, reuse it because it satisfies the ordering contract.
4. If no specialized operation exists, reduce to a more primitive raw operation, such as implementing increment through add, decrement through subtract, `andnot` through `and(~i)`, or conditional helpers through read plus `try_cmpxchg` loops.
5. If no valid fallback exists, either emit an `#error` or declare/call a `*_not_implemented()` symbol to fail the build or link when an unsupported primitive is used.

For memory ordering, the full-ordering wrappers around relaxed read-modify-write operations use:

- `__atomic_pre_full_fence()`
- relaxed operation
- `__atomic_post_full_fence()`

Acquire variants generally execute the relaxed operation first and then call `__atomic_acquire_fence()`. Release variants generally call `__atomic_release_fence()` before the relaxed operation. Load-acquire and store-release have a special native-word path using `smp_load_acquire(&(v)->counter)` and `smp_store_release(&(v)->counter, value)`; non-native-word cases fall back to raw load/store plus explicit atomic fences.

The `try_cmpxchg` fallbacks are compare-exchange adapters. They read the caller-provided expected value, call the corresponding `cmpxchg` operation, update the expected-value pointer when the exchange fails, and return whether the observed value matched. The same pattern appears in macro form for generic pointer operations and in typed inline form for `atomic_t` and `atomic64_t`.

Conditional update helpers use compare-exchange loops. For example, `raw_atomic_fetch_add_unless()` reads the current value, exits if it equals the disallowed value, and otherwise retries `raw_atomic_try_cmpxchg()` until the update succeeds or the observed value changes to the disallowed value. The signed conditional helpers use the same loop structure with checks for negative, positive, or non-negative states.

## Dependencies

The file directly includes `<linux/compiler.h>`, which is expected to provide compiler attributes and branch prediction helpers such as `__always_inline`, `likely()`, and `unlikely()`.

It depends on architecture headers or earlier includes to define the `arch_*` primitive set. Examples include `arch_xchg`, `arch_cmpxchg`, `arch_atomic_read`, `arch_atomic_add`, `arch_atomic_fetch_add_relaxed`, `arch_atomic64_cmpxchg`, and many ordering-specific variants. The generated fallback code intentionally tolerates different architecture capability sets by probing these names with `#if defined(...)`.

It also depends on kernel atomic and barrier helpers that are not defined in this file:

- `__atomic_op_fence`, `__atomic_op_acquire`, `__atomic_op_release`
- `__atomic_pre_full_fence`, `__atomic_post_full_fence`
- `__atomic_acquire_fence`, `__atomic_release_fence`
- `__native_word`
- `smp_load_acquire`, `smp_store_release`

For generic 64-bit support, `CONFIG_GENERIC_ATOMIC64` triggers inclusion of `<asm-generic/atomic64.h>`. Otherwise, the architecture must provide the relevant `arch_atomic64_*` primitives before this header is included.

## Integration Points

This header bridges architecture-level atomic primitives and the rest of the kernel's raw atomic API. Architecture code provides `arch_*` macros or functions; this file supplies the missing raw wrappers with standard names. Higher-level atomic headers can then build normal `atomic_*` and `atomic64_*` APIs on top without needing every architecture to implement every variant by hand.

The `raw_*` compare-exchange and exchange macros are integration points for typed atomic wrappers and for other low-level code that needs direct memory operations. The `raw_atomic_*` and `raw_atomic64_*` inline functions integrate with `atomic_t` and `atomic64_t` users, including `noinstr` code paths where instrumentation-safe primitives are required.

The memory-ordering integration is central: architecture relaxed operations can participate in acquire, release, and full-ordering APIs through common fence wrappers. Conversely, if an architecture provides only a stronger operation, the fallback layer can use it for relaxed or acquire/release variants, trading possible performance for correctness and interface completeness.

The generated nature of the file is also an integration point. Changes to operation families or fallback policy should happen in the generator and related atomic template machinery, not by editing this header directly.

## Risks

The highest risk is incorrect memory ordering. The fallback patterns assume that the fence helpers accurately upgrade relaxed architecture operations to the documented acquire, release, or full-ordering semantics. A misplaced fence or an architecture primitive with weaker-than-advertised behavior would affect many atomic APIs at once.

Another risk is incomplete architecture support surfacing late. Some missing primitives produce compile-time `#error` failures, while generic exchange and compare-exchange macros may route to `*_not_implemented()` declarations. That makes unsupported configurations visible, but the failure mode can vary depending on which wrapper a build reaches.

The fallback loops rely on compare-exchange progress. Architectures with unusual `cmpxchg` behavior, broken forward-progress guarantees, or incorrect return values can break conditional helpers such as `raw_atomic_add_unless()` and `raw_atomic64_dec_if_positive()`.

Type and width assumptions matter. Fallbacks directly access `v->counter`, use `__native_word(atomic_t)` or `__native_word(atomic64_t)`, and route 64-bit operations through generic support when configured. A mismatch between data structure layout, native access width, and architecture atomicity can cause subtle correctness bugs.

Because this file is generated and repetitive, direct hand edits are fragile. Any manual fix here risks being overwritten by regeneration and may leave the generator inconsistent with checked-in output.

## Test and Build Signals

Useful build signals are mostly compile-time. A successful architecture build through this header indicates that the required primitive set or fallback chain exists for each referenced operation. Failures with messages such as `Unable to define raw_atomic_add_return` or `Unable to define raw_atomic64_fetch_xor_release` identify a missing architecture primitive or missing relaxed/full fallback pair.

Link-time failures against symbols such as `raw_xchg_not_implemented()` or `raw_cmpxchg128_not_implemented()` signal that a generic primitive was used without architecture support for either the direct operation or a valid fallback.

Semantic validation should focus on atomic API and memory-model tests rather than this generated header in isolation. Important coverage includes return values for fetch-vs-return operations, `try_cmpxchg` failure-side update of the expected pointer, conditional update loop behavior, 32-bit and 64-bit operation parity, and acquire/release/full ordering litmus-style checks on representative architectures.

Regeneration consistency is also a build signal. Since the file is generated by `scripts/atomic/gen-atomic-fallback.sh`, changes to the generator should reproduce this header deterministically, including the final generator hash comment.
