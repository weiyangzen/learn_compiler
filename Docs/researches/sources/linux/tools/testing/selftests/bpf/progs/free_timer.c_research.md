# Research: sources/linux/tools/testing/selftests/bpf/progs/free_timer.c

## Purpose
Timer lifecycle selftest for verifier cleanup and callback handling. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map map (BPF_MAP_TYPE_HASH)`
- `program start_timer (.maps)`
- `program start_timer (syscall)`
- `program overwrite_timer (syscall)`
- `helper bpf_for`
- `helper bpf_loop`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_timer_init`
- `helper bpf_timer_set_callback`
- `helper bpf_timer_start`
Type declarations visible in this file include `struct map_value`.

## Control Flow
- `start_timer` attaches at `.maps` and calls `bpf_for`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `start_timer` attaches at `syscall` and calls `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `overwrite_timer` attaches at `syscall` and calls `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<time.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_for`, `bpf_loop`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`.
- Local preprocessor symbols shape test cases: `MAX_ENTRIES`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `syscall`, `syscall`.
- Maps provide the user-space synchronization surface: `map (BPF_MAP_TYPE_HASH)`.

## Risks
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<time.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`.
- Important local macros/constants: `MAX_ENTRIES`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
