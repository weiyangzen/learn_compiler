# Research: sources/linux/kernel/bpf/dispatcher.c

## Purpose

This file implements the BPF dispatcher, a small dynamic multiway branch mechanism that turns indirect BPF program calls into generated direct calls when possible. It is used to reduce indirect-call overhead, especially on systems affected by retpoline costs.

## Important APIs/data structures

- `struct bpf_dispatcher` is supplied by surrounding BPF infrastructure and contains the program slots, mutex, executable image, writable image, symbol metadata, active image half, and program count.
- `struct bpf_dispatcher_prog` stores a `bpf_prog *` and a per-entry user refcount.
- `bpf_dispatcher_change_prog()` is the external update entry point for replacing one program with another in a dispatcher.
- `arch_prepare_bpf_dispatcher()` is a weak architecture hook that emits dispatcher code into a writable buffer.
- `__BPF_DISPATCHER_UPDATE()` switches the trampoline/static-call target to the generated dispatcher or `bpf_dispatcher_nop_func`.

## Control flow

`bpf_dispatcher_change_prog()` serializes all updates with `d->mutex`. On first use it allocates a read-only executable packed image and a writable executable buffer, initializes kallsyms metadata, and registers the image symbol.

The change operation records the previous program count, removes the `from` program if present, adds the `to` program if non-null and space exists, and exits early if the effective dispatcher membership did not change. Additions increment BPF program references and initialize per-entry user counts; duplicate additions only increment the entry refcount. Removals decrement the entry user count and clear the slot only when it reaches zero.

`bpf_dispatcher_update()` double-buffers code generation across two halves of one page. If there are programs, it prepares the next half by collecting current `bpf_func` addresses, calling `arch_prepare_bpf_dispatcher()`, and copying the writable buffer into the RO+X image with `bpf_arch_text_copy()`. It then updates the dispatcher target to the new code or the nop function and waits for an RCU grace period before allowing the previous half to be reused.

## Dependencies

The file depends on BPF program lifetime management, BPF JIT executable memory allocation/copy helpers, architecture-specific dispatcher generation, static call or trampoline update machinery, kallsyms image registration, mutexes, refcounts, and RCU synchronization.

## Integration points

Dispatch clients register and unregister programs through `bpf_dispatcher_change_prog()`. Architecture code integrates by overriding `arch_prepare_bpf_dispatcher()`. Generated dispatcher code is reached through the trampoline updated by `__BPF_DISPATCHER_UPDATE()`.

## Risks

If the architecture hook fails or text copy fails, membership changes remain recorded but the callable image may not update, so callers continue through the previous or nop target until a later successful update. Program slot capacity is fixed by `BPF_DISPATCHER_MAX`; excess programs fall back to indirect behavior. Correctness depends on RCU protecting callers executing the old image half while the other half is modified.

## Test/build signals

Build coverage should include architectures with and without a real `arch_prepare_bpf_dispatcher()` implementation. Runtime tests should cover first allocation failure paths, duplicate add/remove refcounting, slot exhaustion, transition between zero and nonzero programs, generated image switching, RCU-delayed half reuse, and fallback behavior when architecture preparation is unsupported.
