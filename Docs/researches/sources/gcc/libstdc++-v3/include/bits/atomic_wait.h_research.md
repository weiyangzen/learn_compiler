# Research: sources/gcc/libstdc++-v3/include/bits/atomic_wait.h

## Purpose
This header implements the internal, platform-adaptive waiting substrate used by atomic wait/notify operations. It decides whether a waited-on object can use a direct platform primitive or must use a proxy representation, stores wait metadata, and exposes the reusable address-based wait and notify helpers that higher-level atomic types call.

## Important APIs/data structures
- `concept __waitable`
  - Restricts candidate waited-on types to scalar, power-of-two-sized objects up to 64 bits.
- Platform type selection:
  - `__platform_wait_t`
  - `__platform_wait_alignment`
  - `__platform_wait_uses_type<_Tp>`
  - These vary across Linux futex, Apple, FreeBSD, and generic fallback branches.
- Utility helpers:
  - `__thread_yield`, `__thread_relax`, and `__atomic_eq`.
- Wait result and flags:
  - `using __wait_value_type = __UINT64_TYPE__;`
  - `struct __wait_result_type` with stored value and timeout bits.
  - `enum class __wait_flags`.
- Wait argument carriers:
  - `struct __wait_args_base`
  - `struct __wait_args`
  - These hold flags, memory order, previous observed value, proxy wait state, object address, and object size.
- Core internal declarations:
  - `__wait_impl(const void*, __wait_args_base&)`
  - `__notify_impl(const void*, bool, const __wait_args_base&)`
- Public internal helpers:
  - `__atomic_wait_address(...)`
  - `__atomic_wait_address_v(...)`
  - `__atomic_notify_address(...)`

## Control flow
- Platform selection happens entirely at compile time via target macros, determining whether the wait engine can block directly on the object representation.
- `__wait_args::_M_setup_wait` decides between direct wait and proxy wait:
  - If the type is not known to be directly waitable on the platform, it may initialize a proxy wait state first.
  - Otherwise it stores the loaded value into `_M_old` for direct waiting.
- `__wait_args::_M_on_wake` updates state after each wake:
  - Handles proxy and non-proxy paths differently.
  - Reuses a recently loaded value from `__wait_result_type` when available to avoid redundant loads.
- `__atomic_wait_address` loops:
  - Load current value.
  - Test predicate.
  - If not satisfied, call `__wait_impl`.
  - Reconcile wake state and try again.
- `__atomic_wait_address_v` is a simplified direct-value form.
- `__atomic_notify_address` constructs matching wait arguments and delegates notification to `__notify_impl`.

## Dependencies
- `<bits/version.h>` for atomic-wait availability gating.
- When enabled: `<bits/gthr.h>`, `<ext/numeric_traits.h>`, and `<bits/stl_pair.h>`.
- The implementation is tightly coupled to target macros such as `_GLIBCXX_HAVE_LINUX_FUTEX`, Apple deployment-version macros, `__FreeBSD__`, `ATOMIC_LONG_LOCK_FREE`, and thread support macros.

## Integration points
- Included by `atomic_base.h` and `atomic_timed_wait.h`.
- Forms the backend abstraction layer between high-level atomic objects and platform-specific wait implementations supplied elsewhere.
- The `__bare_wait` flag allows callers that already track waiter counts to reuse the same wait backend without duplicate contention accounting.

## Risks
- `__atomic_eq` currently uses raw `memcmp` and comments explicitly note it is not correct for all padded representations, so semantic equality can be fragile for some scalar layouts.
- Direct-wait eligibility is platform- and type-dependent; rare combinations can fall into proxy-wait behavior that is harder to reason about.
- This file mixes ABI concerns, platform conditionals, proxy-state plumbing, and wait-loop mechanics, so maintenance errors can affect correctness or performance across multiple targets.
- The path diversity means some branches may see less real-world compilation coverage than common Linux futex builds.

## Test/build signals
- Entire file is gated by `__glibcxx_atomic_wait`.
- Platform-specific build signals are explicit in the macro tree and in `__platform_wait_uses_type`.
- C++20-era constructs such as concepts, `using enum`, and `__builtin_bit_cast` style logic in related helpers indicate modern compiler expectations.
- No direct tests are embedded; the key signals are target-conditional compilation success and correct integration with higher-level atomic wait/notify users.
