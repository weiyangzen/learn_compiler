# Research: sources/linux/tools/testing/selftests/bpf/progs/kfunc_module_order.c
## Purpose
This file is a focused Linux BPF selftest source for module kfunc resolution and ordering between BPF and test modules. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Globals/data symbols: `call_kfunc_xy`, `call_kfunc_yx`, `_license`.
- Kfunc/ksym externs:
- `int bpf_test_modorder_retx(void) __ksym`
- `int bpf_test_modorder_rety(void) __ksym`
- `bpf_test_modorder_retx(void) __ksym`
- `bpf_test_modorder_rety(void) __ksym`
- BPF helper/kfunc calls observed: `bpf_test_modorder_retx`, `bpf_test_modorder_rety`.

## Control Flow
- Program entry is organized by SEC annotations: `classifier`, `license`.
- Notable functions/programs:
- `call_kfunc_xy [SEC("classifier")]`
- `call_kfunc_yx [SEC("classifier")]`

## Dependencies
- Depends on libbpf helper/SEC macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 30 lines.
- SEC sections: `classifier`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
