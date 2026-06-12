# Research: sources/linux/tools/testing/selftests/bpf/progs/kfunc_call_test_subprog.c
## Purpose
This file is a focused Linux BPF selftest source for kfunc calls routed through BPF subprograms. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `bpf_sock`.
- Globals/data symbols: `active_res`, `sk_state_res`, `__noinline`, `kfunc_call_test1`, `_license`.
- Kfunc/ksym externs:
- `const int bpf_prog_active __ksym`
- BPF helper/kfunc calls observed: `bpf_sk_fullsock`, `bpf_per_cpu_ptr`, `bpf_get_smp_processor_id`, `bpf_kfunc_call_test3`, `bpf_kfunc_call_test1`.

## Control Flow
- Program entry is organized by SEC annotations: `tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `f1`
- `kfunc_call_test1 [SEC("tc")]`

## Dependencies
- Depends on BPF selftest kernel module kfunc declarations.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 37 lines.
- SEC sections: `tc`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
