# Research: sources/linux/tools/testing/selftests/bpf/progs/ima.c

## Purpose
Kernel-object and iterator selftest that reads file, VMA, IMA, or DMA-BUF state through tracing/iterator helpers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map ringbuf (BPF_MAP_TYPE_RINGBUF)`
- `program ima_test_common (.maps)`
- `program ima_test_common (license)`
- `program bprm_committed_creds (lsm.s/bprm_committed_creds)`
- `program bprm_creds_for_exec (lsm.s/bprm_creds_for_exec)`
- `program kernel_read_file (lsm.s/kernel_read_file)`
- `global bool use_ima_file_hash`
- `global bool enable_bprm_creds_for_exec`
- `global bool enable_kernel_read_file`
- `global bool test_deny`
- `helper bpf_get_current_pid_tgid`
- `helper bpf_ima_file_hash`
- `helper bpf_ima_inode_hash`
- `helper bpf_ringbuf_reserve`
- `helper bpf_ringbuf_submit`

## Control Flow
- `ima_test_common` attaches at `.maps` and filters or records the current test process; calls `bpf_get_current_pid_tgid`, `bpf_ima_file_hash`, `bpf_ima_inode_hash`, `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`.
- `ima_test_common` attaches at `license` and filters or records the current test process; calls `bpf_get_current_pid_tgid`, `bpf_ima_file_hash`, `bpf_ima_inode_hash`, `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`.
- `bprm_committed_creds` attaches at `lsm.s/bprm_committed_creds` and implements the section-specific assertion with direct C logic.
- `bprm_creds_for_exec` attaches at `lsm.s/bprm_creds_for_exec` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `kernel_read_file` attaches at `lsm.s/kernel_read_file` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_current_pid_tgid`, `bpf_ima_file_hash`, `bpf_ima_inode_hash`, `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `license`, `lsm.s/bprm_committed_creds`, `lsm.s/bprm_creds_for_exec`, `lsm.s/kernel_read_file`.
- Maps provide the user-space synchronization surface: `ringbuf (BPF_MAP_TYPE_RINGBUF)`.
- Top-level globals such as `bool use_ima_file_hash`, `bool enable_bprm_creds_for_exec`, `bool enable_kernel_read_file`, `bool test_deny` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
