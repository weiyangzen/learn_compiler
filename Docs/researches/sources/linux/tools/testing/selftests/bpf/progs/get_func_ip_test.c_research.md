# Research: sources/linux/tools/testing/selftests/bpf/progs/get_func_ip_test.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fentry/bpf_fentry_test1)`
- `program test2 (fexit/bpf_fentry_test2)`
- `program test5 (kprobe/bpf_fentry_test3)`
- `program test5 (kretprobe/bpf_fentry_test4)`
- `program test5 (fmod_ret/bpf_modify_return_test)`
- `program test6 (?kprobe)`
- `global extern bool CONFIG_X86_KERNEL_IBT __kconfig __weak`
- `global __u64 test7_result = 0`
- `kfunc/ksym bpf_fentry_test1`
- `kfunc/ksym bpf_modify_return_test`
- `helper bpf_fentry_test1`
- `helper bpf_get_func_ip`
- `helper bpf_modify_return_test`

## Control Flow
- `test1` attaches at `license` and implements the section-specific assertion with direct C logic.
- `test1` attaches at `fentry/bpf_fentry_test1` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test2` attaches at `fexit/bpf_fentry_test2` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test5` attaches at `kprobe/bpf_fentry_test3` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test5` attaches at `kretprobe/bpf_fentry_test4` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test5` attaches at `fmod_ret/bpf_modify_return_test` and calls `bpf_get_func_ip`.
- `test6` attaches at `?kprobe` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_fentry_test1`, `bpf_get_func_ip`, `bpf_modify_return_test`, `bpf_fentry_test1`, `bpf_modify_return_test`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fentry/bpf_fentry_test1`, `fexit/bpf_fentry_test2`, `kprobe/bpf_fentry_test3`, `kretprobe/bpf_fentry_test4`, `fmod_ret/bpf_modify_return_test`, `?kprobe`.
- Top-level globals such as `extern bool CONFIG_X86_KERNEL_IBT __kconfig __weak`, `__u64 test7_result` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
