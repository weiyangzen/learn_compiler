# Research: sources/linux/rust/helpers/task.c

## Purpose
This file provides Rust-callable C helper coverage for task, uid, and namespace helpers. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps reschedule checks, current task/user namespace, task refcounting, uid/euid access, uid comparison, and tgid lookup. Observed wrapper symbols include: rust_helper_might_resched, rust_helper_get_task_struct, rust_helper_put_task_struct, rust_helper_task_uid, rust_helper_task_euid, rust_helper_from_kuid, rust_helper_uid_eq, rust_helper_current_euid, rust_helper_task_tgid_nr_ns. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
Rust task abstractions use this for identity, refcounts, and namespace-aware PID data. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: linux/kernel.h, linux/sched/task.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for task, uid, and namespace helpers; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.
