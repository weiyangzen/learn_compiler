# Research: sources/linux/tools/testing/selftests/bpf/progs/lsm_cgroup_nonvoid.c
## Purpose
This file is a focused Linux BPF selftest source for negative/edge behavior for non-void cgroup LSM attachment return conventions. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `_license`, `BPF_PROG`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `lsm_cgroup/inet_csk_clone`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `BPF_PROG [SEC("lsm_cgroup/inet_csk_clone")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.

## Test/Build Signals
- Source length: 14 lines.
- SEC sections: `license`, `lsm_cgroup/inet_csk_clone`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
