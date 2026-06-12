# Research: sources/linux/tools/testing/selftests/bpf/progs/test_subprogs.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_subprogs.c` exercises BPF-to-BPF subprogram calls, noinline functions, global state, and verifier call graph handling. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `prog1` (`raw_tp/sys_enter`), `prog2` (`raw_tp/sys_exit`), `prog3` (`raw_tp/sys_enter`), `prog4` (`raw_tp/sys_exit`).
- maps `array` (BPF_MAP_TYPE_ARRAY).
- types `task_struct`.
- helpers/subprograms `sub1`, `sub5`, `sub2`, `sub3`, `sub4`, `get_task_tgid`, `empty_callback`.
- globals `LICENSE`, `res1`, `res2`, `res3`, `res4`.

## Control Flow
The executable BPF entry points are `prog1` in `raw_tp/sys_enter`, `prog2` in `raw_tp/sys_exit`, `prog3` in `raw_tp/sys_enter`, `prog4` in `raw_tp/sys_exit`. Control intentionally crosses BPF subprogram and object-linking boundaries so the verifier, linker, and skeleton generation paths observe the call graph and symbol visibility. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_task`, `bpf_loop`, `bpf_map_lookup_elem`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
