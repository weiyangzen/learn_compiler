# Research: sources/linux/tools/testing/selftests/bpf/progs/test_task_under_cgroup.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_task_under_cgroup.c` checks task membership testing against a cgroup-array map from a BPF program. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `tp_btf_run` (`tp_btf/task_newtask`), `lsm_run` (`lsm.s/bpf`).
- types `cgroup`, `task_struct`, `bpf_attr`.
- helpers/subprograms `bpf_task_under_cgroup`, `bpf_cgroup_release`, `bpf_task_release`, `BPF_PROG`.
- globals `local_pid`, `cgid`, `remote_pid`, `_license`.

## Control Flow
The executable BPF entry points are `tp_btf_run` in `tp_btf/task_newtask`, `lsm_run` in `lsm.s/bpf`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_get_current_pid_tgid`, `bpf_get_current_task_btf`, `bpf_task_acquire`, `bpf_task_release`, `bpf_task_under_cgroup`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
