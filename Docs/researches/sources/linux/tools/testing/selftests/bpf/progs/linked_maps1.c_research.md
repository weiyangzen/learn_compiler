# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_maps1.c
## Purpose
This file is a focused Linux BPF selftest source for static linking of map definitions and references across BPF objects. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Local/declared structs: `my_key`, `my_value`.
- BPF maps:
- `map1 (BPF_MAP_TYPE_HASH)`
- Globals/data symbols: `output_first1`, `output_second1`, `output_weak1`, `BPF_PROG`, `LICENSE`.
- BPF helper/kfunc calls observed: `bpf_map_update_elem`, `bpf_map_lookup_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `raw_tp/sys_enter`, `raw_tp/sys_exit`, `license`.
- Notable functions/programs:
- `BPF_PROG [SEC("raw_tp/sys_enter")]`
- `BPF_PROG [SEC("raw_tp/sys_exit")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 82 lines.
- SEC sections: `.maps`, `raw_tp/sys_enter`, `raw_tp/sys_exit`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__weak`.
- GPL license section present: yes.
