# Research: sources/linux/tools/testing/selftests/bpf/progs/test_subprogs_extable.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_subprogs_extable.c` tests subprogram exception-table and faultable memory-read handling through BPF subprogram calls. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handle_fexit_ret_subprogs` (`fexit/bpf_testmod_return_ptr`), `handle_fexit_ret_subprogs2` (`fexit/bpf_testmod_return_ptr`), `handle_fexit_ret_subprogs3` (`fexit/bpf_testmod_return_ptr`).
- maps `test_array` (BPF_MAP_TYPE_ARRAY).
- types `file`.
- helpers/subprograms `test_cb`, `BPF_PROG`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `handle_fexit_ret_subprogs` in `fexit/bpf_testmod_return_ptr`, `handle_fexit_ret_subprogs2` in `fexit/bpf_testmod_return_ptr`, `handle_fexit_ret_subprogs3` in `fexit/bpf_testmod_return_ptr`. Control intentionally crosses BPF subprogram and object-linking boundaries so the verifier, linker, and skeleton generation paths observe the call graph and symbol visibility. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_for_each_map_elem`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 3 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
