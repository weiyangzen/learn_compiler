# Research: sources/linux/tools/testing/selftests/bpf/progs/crypto_sanity.c

## Purpose
BPF crypto kfunc selftest that exercises crypto context acquisition, encryption/decryption paths, and result reporting. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program skb_crypto_setup (syscall)`
- `program decrypt_sanity (tc)`
- `program encrypt_sanity (tc)`
- `global u16 udp_test_port = 7777`
- `global u32 authsize, key_len`
- `global char algo[128] = {}`
- `global char dst[16] = {}, dst_bad[8] = {}`
- `global int status`
- `helper bpf_crypto_ctx_create`
- `helper bpf_crypto_decrypt`
- `helper bpf_crypto_encrypt`
- `helper bpf_dynptr_adjust`
- `helper bpf_dynptr_from_mem`
- `helper bpf_dynptr_from_skb`
- `helper bpf_skb_load_bytes`
- `helper bpf_skb_pull_data`

## Control Flow
- `skb_crypto_setup` attaches at `syscall` and records status in global `err`; calls `bpf_crypto_ctx_create`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `decrypt_sanity` attaches at `tc` and records status in global `err`; calls `bpf_crypto_decrypt`, `bpf_dynptr_from_mem`.
- `encrypt_sanity` attaches at `tc` and records status in global `err`; calls `bpf_crypto_encrypt`, `bpf_dynptr_from_mem`.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- BPF helper/kfunc calls used in the source include `bpf_crypto_ctx_create`, `bpf_crypto_decrypt`, `bpf_crypto_encrypt`, `bpf_dynptr_adjust`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`, `bpf_skb_load_bytes`, `bpf_skb_pull_data`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `syscall`, `tc`, `tc`.
- Top-level globals such as `u16 udp_test_port`, `u32 authsize, key_len`, `char algo[128]`, `char dst[16]`, `int status` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
