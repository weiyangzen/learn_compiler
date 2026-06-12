# Research: sources/linux/tools/testing/selftests/bpf/progs/compute_live_registers.c

## Purpose
BPF selftest source that validates a narrow verifier, helper, or attachment behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map test_map (BPF_MAP_TYPE_ARRAY)`
- `map arena (BPF_MAP_TYPE_ARENA)`
- `program SEC (.maps)`
- `program __log_level (socket)`
- `helper bpf_arena_alloc_pages`

## Control Flow
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `__log_level` attaches at `socket` and implements the section-specific assertion with direct C logic.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `"../../../include/linux/filter.h"`, `"bpf_arena_common.h"`, `"bpf_misc.h"`.
- BPF helper/kfunc calls used in the source include `bpf_arena_alloc_pages`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `socket`.
- Maps provide the user-space synchronization surface: `test_map (BPF_MAP_TYPE_ARRAY)`, `arena (BPF_MAP_TYPE_ARENA)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `"../../../include/linux/filter.h"`, `"bpf_arena_common.h"`, `"bpf_misc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
