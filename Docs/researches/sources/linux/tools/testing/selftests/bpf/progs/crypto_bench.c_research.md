# Research: sources/linux/tools/testing/selftests/bpf/progs/crypto_bench.c

## Purpose
BPF crypto kfunc selftest that exercises crypto context acquisition, encryption/decryption paths, and result reporting. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program crypto_setup (syscall)`
- `program crypto_encrypt (tc)`
- `program crypto_decrypt (tc)`
- `global char cipher[128] = {}`
- `global u32 key_len, authsize`
- `global char dst[256] = {}`
- `global u8 key[256] = {}`
- `global long hits = 0`
- `global int status`
- `helper bpf_crypto_ctx_create`
- `helper bpf_crypto_decrypt`
- `helper bpf_crypto_encrypt`
- `helper bpf_dynptr_from_mem`
- `helper bpf_dynptr_from_skb`

## Control Flow
- `crypto_setup` attaches at `syscall` and records status in global `err`; calls `bpf_crypto_ctx_create`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `crypto_encrypt` attaches at `tc` and calls `bpf_crypto_encrypt`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `crypto_decrypt` attaches at `tc` and calls `bpf_crypto_decrypt`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- BPF helper/kfunc calls used in the source include `bpf_crypto_ctx_create`, `bpf_crypto_decrypt`, `bpf_crypto_encrypt`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `syscall`, `tc`, `tc`.
- Top-level globals such as `char cipher[128]`, `u32 key_len, authsize`, `char dst[256]`, `u8 key[256]`, `long hits`, `int status` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
