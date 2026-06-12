# Research: sources/linux/tools/testing/selftests/bpf/progs/lsm_tailcall.c
## Purpose
This file is a focused Linux BPF selftest source for tail calls from LSM hooks and hook-specific return handling. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_helpers.h>`.
- BPF maps:
- `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`
- Globals/data symbols: `_license`, `lsm_file_permission_prog`, `lsm_kernfs_init_security_prog`, `lsm_kernfs_init_security_entry`.
- BPF helper/kfunc calls observed: `bpf_tail_call_static`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `lsm/file_permission`, `lsm/kernfs_init_security`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `lsm_file_permission_prog [SEC("lsm/file_permission")]`
- `lsm_kernfs_init_security_prog [SEC("lsm/kernfs_init_security")]`
- `lsm_kernfs_init_security_entry [SEC("lsm/kernfs_init_security")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 34 lines.
- SEC sections: `license`, `.maps`, `lsm/file_permission`, `lsm/kernfs_init_security`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
