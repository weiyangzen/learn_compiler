# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_vars1.c
## Purpose
This file is a focused Linux BPF selftest source for static linking of data variables, weak variables, and global state across BPF objects. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `input_bss1`, `input_data1`, `input_bss_weak`, `input_data_weak`, `output_bss1`, `output_data1`, `output_rodata1`, `output_sink1`, `BPF_PROG`, `LICENSE`.
- Kfunc/ksym externs:
- `const void bpf_link_fops __ksym`

## Control Flow
- Program entry is organized by SEC annotations: `raw_tp/sys_enter`, `license`.
- Notable functions/programs:
- `get_bss_res`
- `BPF_PROG [SEC("raw_tp/sys_enter")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 54 lines.
- SEC sections: `raw_tp/sys_enter`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__weak`.
- GPL license section present: yes.
