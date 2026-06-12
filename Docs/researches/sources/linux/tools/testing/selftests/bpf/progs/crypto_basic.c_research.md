# Research: sources/linux/tools/testing/selftests/bpf/progs/crypto_basic.c

## Purpose
BPF crypto kfunc selftest that exercises crypto context acquisition, encryption/decryption paths, and result reporting. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program crypto_release (syscall)`
- `program __msg (syscall)`
- `helper bpf_crypto_ctx_acquire`
- `helper bpf_crypto_ctx_create`
- `helper bpf_crypto_ctx_release`

## Control Flow
- `crypto_release` attaches at `syscall` and records status in global `err`; calls `bpf_crypto_ctx_create`, `bpf_crypto_ctx_release`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `syscall` and records status in global `err`; calls `bpf_crypto_ctx_acquire`, `bpf_crypto_ctx_create`, `bpf_crypto_ctx_release`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- BPF helper/kfunc calls used in the source include `bpf_crypto_ctx_acquire`, `bpf_crypto_ctx_create`, `bpf_crypto_ctx_release`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `syscall`, `syscall`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`, `"crypto_common.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
