# Research: sources/linux/tools/testing/selftests/bpf/progs/test_subskeleton_lib.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_subskeleton_lib.c` is a library-side BPF object for subskeleton tests, exposing maps, globals, and functions used through libbpf subskeletons. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `lib_perf_handler` (`perf_event`).
- maps `map1` (BPF_MAP_TYPE_HASH), `map2` (BPF_MAP_TYPE_HASH).
- types `pt_regs`.
- helpers/subprograms `lib_routine`.
- globals `var1`, `var2`, `libout1`, `var4`, `LICENSE`.

## Control Flow
The executable BPF entry points are `lib_perf_handler` in `perf_event`. Control intentionally crosses BPF subprogram and object-linking boundaries so the verifier, linker, and skeleton generation paths observe the call graph and symbol visibility. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdbool.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_map_update_elem`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
