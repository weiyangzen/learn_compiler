# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lsm_cgroup.c

## Purpose
Validates cgroup-scoped BPF LSM attachment, replacement, link update, trampoline reuse, and socket policy effects. It also checks that non-void cgroup LSM programs are rejected.

## Important APIs/data structures
Uses `lsm_cgroup.skel.h`, `lsm_cgroup_nonvoid.skel.h`, `bpf_prog_attach`, `bpf_prog_attach_opts`, `bpf_link_create`, `bpf_link_update`, and `bpf_prog_query_opts`. `query_prog_cnt()` optionally loads vmlinux BTF and counts attached programs by `attach_btf_id`.

## Control flow
The functional subtest creates three cgroups, loads programs for socket allocation, clone, post-create, and bind hooks, attaches/replaces them with both prog and link APIs, and verifies per-hook counts. It then creates AF_UNIX, AF_INET6, AF_PACKET, and passive-open sockets to validate policy, priority side effects, and BSS call counters. It finally joins an empty cgroup to verify the policy no longer applies. The nonvoid subtest expects skeleton open/load to fail.

## Dependencies
Requires cgroup helpers, vmlinux BTF, socket/network helpers, cgroup LSM support, and optional awareness of AppArmor/SELinux/SMACK kconfig effects.

## Integration points
Connects BPF LSM infrastructure to cgroup attachment APIs, BTF symbol resolution, socket creation/bind/clone hooks, and link replacement semantics.

## Risks
Counts vary when non-BPF LSMs permit AF_UNIX, and the test handles that through kconfig checks. Attach may return `-ENOTSUPP`, causing skip. Cleanup intentionally leaves one link fd unclosed to exercise cgroup release cleanup.

## Test/build signals
Passing signals include correct program counts after attach/replace, expected socket allow/deny behavior, expected `SO_PRIORITY` values, correct BSS call counters, and rejection of the non-void LSM skeleton.
