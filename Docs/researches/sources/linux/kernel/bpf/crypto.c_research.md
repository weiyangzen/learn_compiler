# Research: sources/linux/kernel/bpf/crypto.c

## Purpose

This file exposes BPF kfunc support for kernel crypto operations. It lets sleepable BPF syscall programs create refcounted crypto contexts from algorithm parameters, lets runtime BPF programs acquire/release those contexts, and provides encrypt/decrypt kfuncs over BPF dynptr buffers for sched_cls, sched_act, and XDP programs.

## Important APIs/data structures

- `struct bpf_crypto_params` is the BPF-facing initialization contract: crypto type string, algorithm string, key bytes/length, reserved bytes, and authentication tag size.
- `struct bpf_crypto_ctx` owns a registered `bpf_crypto_type`, a crypto transform pointer, IV/state length, RCU head, and refcount.
- `struct bpf_crypto_type_list`, `bpf_crypto_types`, and `bpf_crypto_types_sem` maintain a module-backed registry of crypto providers.
- `bpf_crypto_register_type()` and `bpf_crypto_unregister_type()` are GPL exports for provider modules.
- Kfuncs: `bpf_crypto_ctx_create()`, `bpf_crypto_ctx_acquire()`, `bpf_crypto_ctx_release()`, `bpf_crypto_decrypt()`, and `bpf_crypto_encrypt()`.
- `bpf_crypto_ctx_release_dtor()` is registered as the BTF destructor for `struct bpf_crypto_ctx` kptr storage.

## Control flow

Provider registration takes the write side of `bpf_crypto_types_sem`, rejects duplicate names, allocates a list node, and inserts the provider. Lookup takes the read side, compares names, and pins the owning module with `try_module_get()`.

`bpf_crypto_ctx_create()` validates the parameter pointer, exact structure size, reserved bytes, crypto type, algorithm support, authsize compatibility, and key length. It allocates `bpf_crypto_ctx`, allocates the provider transform, optionally configures authentication size, sets the key, checks `CRYPTO_TFM_NEED_KEY`, computes `siv_len` from provider IV and state sizes, initializes the refcount, and returns an acquired context. Every failure path unwinds transform allocation, context allocation, and provider module reference.

`bpf_crypto_ctx_acquire()` increments the context refcount only if nonzero. `bpf_crypto_ctx_release()` drops the refcount and schedules `crypto_free_cb()` via RCU on the last reference. The callback frees the provider transform, drops the provider module reference, and releases the context.

`bpf_crypto_encrypt()` and `bpf_crypto_decrypt()` adapt public `struct bpf_dynptr` pointers to kernel dynptrs and call `bpf_crypto_crypt()`. That helper rejects readonly destinations, requires nonempty source/destination, requires `src_len <= dst_len`, requires the supplied IV/state dynptr size to match `ctx->siv_len`, obtains linear dynptr data pointers, then dispatches to the provider `encrypt` or `decrypt` operation.

Initialization registers separate BTF kfunc sets: creation/acquire/release for `BPF_PROG_TYPE_SYSCALL`, crypt operations for sched_cls, sched_act, and XDP, plus the context destructor.

## Dependencies

The file depends on BPF kfunc/BTF registration, BPF dynptr internals, module reference counting, RCU, refcounting, the BPF allocator helpers (`kmalloc_obj`, `kzalloc_obj`), and provider callbacks from `linux/bpf_crypto.h`. It also relies on Linux crypto transform flags such as `CRYPTO_TFM_NEED_KEY`.

## Integration points

Crypto provider modules integrate by registering `struct bpf_crypto_type` implementations. BPF programs integrate through BTF-described kfuncs and kptr lifetime rules. Map kptr storage relies on the registered destructor, while packet-processing program types use the encrypt/decrypt kfunc set under RCU.

## Risks

The BPF ABI is strict: `params__sz` must exactly match `struct bpf_crypto_params`, so layout changes need compatibility handling. `siv_len` couples provider IV and state sizes to caller-supplied dynptr sizing; mismatches fail at runtime. Provider callbacks must be safe under the program types where crypt kfuncs are exposed. Memory lifetime depends on correct refcount, module pinning, and RCU delayed free behavior.

## Test/build signals

Build coverage should include BTF kfunc ID generation, provider modules implementing `bpf_crypto_type`, and all enabled program types that register the kfunc sets. Runtime tests should cover invalid params size/reserved fields, unknown type, unsupported algorithm, bad authsize/key length, dynptr readonly and sizing failures, successful encrypt/decrypt, acquire/release balancing, map kptr destructor release, and provider unregister behavior.
