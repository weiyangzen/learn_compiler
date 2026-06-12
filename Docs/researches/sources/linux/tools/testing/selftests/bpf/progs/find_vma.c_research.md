# Research: sources/linux/tools/testing/selftests/bpf/progs/find_vma.c

## Purpose
Kernel-object and iterator selftest that reads file, VMA, IMA, or DMA-BUF state through tracing/iterator helpers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program check_vma (license)`
- `program handle_getpid (raw_tp/sys_enter)`
- `program handle_pe (perf_event)`
- `global char d_iname[DNAME_INLINE_LEN] = {0}`
- `global __u32 found_vm_exec = 0`
- `global __u64 addr = 0`
- `global int find_zero_ret = -1`
- `global int find_addr_ret = -1`
- `helper bpf_find_vma`
- `helper bpf_get_current_task_btf`
- `helper bpf_probe_read_kernel_str`
Type declarations visible in this file include `struct callback_ctx`.

## Control Flow
- `check_vma` attaches at `license` and implements the section-specific assertion with direct C logic.
- `handle_getpid` attaches at `raw_tp/sys_enter` and filters or records the current test process; calls `bpf_find_vma`, `bpf_get_current_task_btf`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `handle_pe` attaches at `perf_event` and filters or records the current test process; calls `bpf_find_vma`, `bpf_get_current_task_btf`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_find_vma`, `bpf_get_current_task_btf`, `bpf_probe_read_kernel_str`.
- Local preprocessor symbols shape test cases: `VM_EXEC`, `DNAME_INLINE_LEN`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `raw_tp/sys_enter`, `perf_event`.
- Top-level globals such as `char d_iname[DNAME_INLINE_LEN]`, `__u32 found_vm_exec`, `__u64 addr`, `int find_zero_ret`, `int find_addr_ret` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Important local macros/constants: `VM_EXEC`, `DNAME_INLINE_LEN`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
