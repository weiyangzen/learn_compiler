# Research: sources/linux/tools/testing/selftests/bpf/progs/lsm_cgroup.c
## Purpose
This file is a focused Linux BPF selftest source for BPF cgroup LSM hooks for socket lifecycle and bind policy. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Key macros/constants: `AF_PACKET 17`, `AF_UNIX 1`, `EPERM 1`.
- Local/declared structs: `sock`, `sockaddr`, `sockaddr_ll`.
- BPF maps:
- `cgroup_storage (BPF_MAP_TYPE_CGROUP_STORAGE)`
- Globals/data symbols: `_license`, `called_socket_post_create`, `called_socket_post_create2`, `called_socket_bind`, `called_socket_bind2`, `called_socket_alloc`, `called_socket_clone`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_get_local_storage`, `bpf_setsockopt`, `bpf_getsockopt`, `bpf_probe_read_kernel`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `lsm_cgroup/socket_post_create`, `lsm_cgroup/socket_bind`, `lsm_cgroup/sk_alloc_security`, `lsm_cgroup/inet_csk_clone`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `BPF_PROG [SEC("lsm_cgroup/socket_post_create")]`
- `BPF_PROG [SEC("lsm_cgroup/socket_bind")]`
- `BPF_PROG [SEC("lsm_cgroup/sk_alloc_security")]`
- `BPF_PROG [SEC("lsm_cgroup/inet_csk_clone")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, network tracing type shims.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 192 lines.
- SEC sections: `license`, `.maps`, `lsm_cgroup/socket_post_create`, `lsm_cgroup/socket_bind`, `lsm_cgroup/sk_alloc_security`, `lsm_cgroup/inet_csk_clone`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__weak`.
- GPL license section present: yes.
