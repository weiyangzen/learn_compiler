# Research: sources/linux/arch/x86/include/asm/uaccess_64.h

## Purpose
Implements the 64-bit x86 raw usercopy backend, tagged-address sanitization, access-range validation, nontemporal copy helpers, and user-memory clearing primitives used by the generic x86 `uaccess` layer.

## Important APIs/Data Structures
Important interfaces include `USER_PTR_MAX`, `valid_user_address()`, `mask_user_address()`, `masked_user_access_begin()`, `__access_ok()`, `copy_user_generic()`, `raw_copy_from_user()`, `raw_copy_to_user()`, `copy_to_nontemporal()`, `copy_user_flushcache()`, `copy_from_user_inatomic_nontemporal()`, `copy_from_user_flushcache()`, `__clear_user()`, and `clear_user()`. Under `CONFIG_ADDRESS_MASKING`, `untagged_addr()` and `untagged_addr_remote()` provide LAM-aware pointer cleanup.

## Control Flow
User pointers first go through `__access_ok()` or masking helpers, then block copies run through `copy_user_generic()`, which enables SMAP via `stac()`, selects either plain `rep movsb` or `rep_movs_alternative()` with `ALTERNATIVE`, and relies on exception tables to leave the residual byte count in `len`. Nontemporal and flushcache variants add KASAN destination checks and different data-movement helpers, while `__clear_user()` mirrors the pattern with `rep stosb` or `rep_stos_alternative()`.

## Dependencies
This header depends on compiler and lockdep helpers, KASAN checks, alternative patching, x86 CPU features, percpu support, page definitions, and optionally runtime-constant support plus LAM-related per-CPU masking state. It assumes the SMAP toggles and higher-level wrappers in `uaccess.h`.

## Integration Points
All 64-bit generic usercopy traffic ultimately lands here for the raw block operations. It also integrates with x86 address-tagging support, persistent-memory style cache-flush copying, and fast string instruction alternatives driven by CPU capabilities.

## Risks
The access-validation logic deliberately uses architecture assumptions about canonical address layout and guard pages; if those assumptions drift, `__access_ok()` can become too permissive. The combination of LAM masking, SMAP windows, alternatives, and fault-restart semantics makes this path extremely performance-sensitive and easy to break in ways that only appear under specific CPUs or faulting workloads.

## Test/Build Signals
Key build signals are `CONFIG_ADDRESS_MASKING` and the alternative patching infrastructure. Runtime validation comes from copy-to/from-user stress, tag-bearing user pointers under LAM, fault-injection in block copies, nontemporal copy correctness, and observing correct residual lengths from faulting operations.
