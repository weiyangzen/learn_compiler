# Research: sources/linux/tools/testing/selftests/bpf/progs/kfunc_implicit_args.c
## Purpose
This file is a focused Linux BPF selftest source for kfunc calls that depend on implicit context arguments. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Globals/data symbols: `_license`, `test_kfunc_implicit_arg`, `test_kfunc_implicit_arg_impl_illegal`, `test_kfunc_implicit_arg_legacy`, `test_kfunc_implicit_arg_legacy_impl`.
- Kfunc/ksym externs:
- `int bpf_kfunc_implicit_arg(int a) __weak __ksym`
- `int bpf_kfunc_implicit_arg_impl(int a, struct bpf_prog_aux *aux) __weak __ksym`
- `int bpf_kfunc_implicit_arg_legacy(int a, int b) __weak __ksym`
- `int bpf_kfunc_implicit_arg_legacy_impl(int a, int b, struct bpf_prog_aux *aux) __weak __ksym`
- BPF helper/kfunc calls observed: `bpf_kfunc_implicit_arg`, `bpf_kfunc_implicit_arg_impl`, `bpf_kfunc_implicit_arg_legacy`, `bpf_kfunc_implicit_arg_legacy_impl`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `syscall`.
- Notable functions/programs:
- `test_kfunc_implicit_arg [SEC("syscall")]`
- `test_kfunc_implicit_arg_impl_illegal [SEC("syscall")]`
- `test_kfunc_implicit_arg_legacy [SEC("syscall")]`
- `test_kfunc_implicit_arg_legacy_impl [SEC("syscall")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.

## Test/Build Signals
- Source length: 41 lines.
- SEC sections: `license`, `syscall`.
- Annotation profile: negative verifier fixture with 1 expected failure annotation(s) and 3 explicit retval check(s).
- Verifier/test attributes present: `__failure`, `__retval`, `__weak`.
- Verifier log fragments encoded in source:
- `cannot find address for kernel function bpf_kfunc_implicit_arg_impl`
- GPL license section present: yes.
