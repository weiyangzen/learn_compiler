# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_funcs1.c
## Purpose
This file is a focused Linux BPF selftest source for BPF static linking of functions, weak symbols, and cross-object subprogram calls. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`.
- Globals/data symbols: `syscall_id`, `output_val1`, `output_ctx1`, `output_weak1`, `set_output_val1`, `BPF_PROG`, `LICENSE`.
- BPF helper/kfunc calls observed: `bpf_core_type_size`, `bpf_cast_to_kern_ctx`, `bpf_get_current_pid_tgid`.

## Control Flow
- Program entry is organized by SEC annotations: `?raw_tp/sys_enter`, `license`.
- Notable functions/programs:
- `subprog`
- `set_output_val1`
- `set_output_ctx1`
- `BPF_PROG [SEC("?raw_tp/sys_enter")]`
- `kfunc_gen1`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 97 lines.
- SEC sections: `?raw_tp/sys_enter`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__weak`, `__hidden`.
- GPL license section present: yes.
