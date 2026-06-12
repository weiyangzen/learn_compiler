# Research: sources/linux/tools/testing/selftests/bpf/progs/crypto_common.h

## Purpose
Header with shared crypto constants, keys, buffers, and operation descriptors. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program crypto_ctx_value_lookup (.maps)`
- `kfunc/ksym bpf_crypto_ctx_acquire`
- `kfunc/ksym bpf_crypto_ctx_create`
- `kfunc/ksym bpf_crypto_ctx_release`
- `kfunc/ksym bpf_crypto_decrypt`
- `kfunc/ksym bpf_crypto_encrypt`
- `helper bpf_crypto_ctx_acquire`
- `helper bpf_crypto_ctx_create`
- `helper bpf_crypto_ctx_release`
- `helper bpf_crypto_decrypt`
- `helper bpf_crypto_encrypt`
- `helper bpf_kptr_xchg`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
Type declarations visible in this file include `struct bpf_crypto_ctx`, `struct bpf_crypto_ctx`, `struct __crypto_ctx_value`, `struct array_map`.

## Control Flow
- `crypto_ctx_value_lookup` attaches at `.maps` and calls `bpf_map_lookup_elem`.

## Dependencies
- Source-level dependencies are `"errno.h"`, `<stdbool.h>`.
- BPF helper/kfunc calls used in the source include `bpf_crypto_ctx_acquire`, `bpf_crypto_ctx_create`, `bpf_crypto_ctx_release`, `bpf_crypto_decrypt`, `bpf_crypto_encrypt`, `bpf_kptr_xchg`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_crypto_ctx_acquire`, `bpf_crypto_ctx_create`, `bpf_crypto_ctx_release`, `bpf_crypto_decrypt`, `bpf_crypto_encrypt`.
- Local preprocessor symbols shape test cases: `_CRYPTO_COMMON_H`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"errno.h"`, `<stdbool.h>`.
- Important local macros/constants: `_CRYPTO_COMMON_H`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
