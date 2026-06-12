# Research: sources/linux/tools/testing/selftests/bpf/progs/ksym_race.c
## Purpose
This file is a focused Linux BPF selftest source for kernel symbol lookup race coverage through ksym access. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`.
- Globals/data symbols: `ksym_fail`, `_license`.
- Kfunc/ksym externs:
- `int bpf_testmod_ksym_percpu __ksym`
- BPF helper/kfunc calls observed: `bpf_this_cpu_ptr`.

## Control Flow
- Program entry is organized by SEC annotations: `tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `ksym_fail [SEC("tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 13 lines.
- SEC sections: `tc`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
