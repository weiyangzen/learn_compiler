# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sysctl_prog.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_sysctl_prog.c` implements cgroup sysctl read and write policy checks plus value parsing for sysctl selftests. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `sysctl_tcp_mem` (`cgroup/sysctl`).
- types `bpf_sysctl`.
- helpers/subprograms `is_tcp_mem`.
- globals `tcp_mem_name`, `_license`.
- macros/constants `MAX_ULONG_STR_LEN`, `MAX_VALUE_STR_LEN`.

## Control Flow
The executable BPF entry points are `sysctl_tcp_mem` in `cgroup/sysctl`. Control starts from cgroup sysctl hooks, reads sysctl name or value data, applies bounded loops or parsing decisions, and returns allow/deny-style results. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdint.h`, `string.h`, `linux/stddef.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`; local selftest headers `bpf_compiler.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_strtoul`, `bpf_sysctl_get_current_value`, `bpf_sysctl_get_name`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
