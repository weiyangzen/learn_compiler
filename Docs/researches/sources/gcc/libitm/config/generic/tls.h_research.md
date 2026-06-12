# Research: sources/gcc/libitm/config/generic/tls.h

## Purpose
Declares the generic TLS container and inline accessors for the current transaction object and active dispatch table. It also defines the default stack-masking helpers used to exclude libitm’s own stack frames from transactional memory tracking.

## Important APIs/Data Structures
The main structure is `gtm_thread_tls`, which can contain `gtm_thread *thr` and `abi_dispatch *disp` depending on target overrides. Important inline APIs are `gtm_thr()`, `set_gtm_thr()`, `abi_disp()`, `set_abi_disp()`, `mask_stack_top()`, and the declaration of `mask_stack_bottom()`.

## Control Flow
Preprocessor guards strip out fields and accessors when a target provides faster arch-specific implementations. Otherwise, inline helpers route directly through the `__thread _gtm_thr_tls` object and stack masking uses `tx->jb.cfa` as the top bound plus the out-of-line bottom helper.

## Dependencies
Depends on target macros such as `HAVE_ARCH_GTM_THREAD`, `HAVE_ARCH_GTM_THREAD_DISP`, and `HAVE_ARCH_GTM_MASK_STACK`, plus the out-of-line definitions in `config/generic/tls.cc`. Consumers include most runtime code that needs the current transaction or dispatch instance.

## Integration Points
This header is the central per-thread state access layer for libitm. Target-specific TLS headers such as `config/linux/x86/tls.h` include and override it, while generic runtime code like `beginend.cc`, `alloc_c.cc`, `alloc_cpp.cc`, and `barrier.cc` reads through these helpers.

## Risks
The interface is deceptively simple but extremely central: mistakes here break nearly every runtime path. The stack masking comments also acknowledge that the bottom calculation is a heuristic, so changes elsewhere can invalidate assumptions without any type-level warning.

## Test/Build Signals
Good signals are cross-target builds that select both generic and arch-specific TLS, plus transactional tests that stress nested transactions and stack-resident writes. Missing TLS symbols or wrong dispatch routing usually point back here or to an override header.
