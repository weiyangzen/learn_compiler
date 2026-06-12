# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_htab.c

## Purpose
Implements an arena-backed hash table workload to test BPF arena allocation, address-space casts, bounded loops, and user visibility of arena objects.

## Important APIs/Data Structures
Defines a `BPF_MAP_TYPE_ARENA`, includes `bpf_arena_htab.h`, and uses globals `htab_for_user`, `skip`, `zero`, arena array `arr1`, and normal array `arr2`.

## Control Flow
`arena_htab_llvm()` allocates a hash table in arena memory, casts it for kernel access, initializes it, inserts up to 100000 elements while touching arena array bytes, updates the first 1000 entries while touching `arr2`, then casts the table back for user access and stores it in `htab_for_user`. If address-space support is unavailable, it sets `skip`.

## Dependencies
Depends on `vmlinux.h`, BPF helper/tracing/core-read headers, `bpf_experimental.h`, `bpf_arena_htab.h`, address-space cast feature macros, and optional `BPF_ARENA_FORCE_ASM`.

## Integration Points
Integrates arena allocation helpers with reusable arena hash-table code and user-space mmap inspection through `htab_for_user`.

## Risks
Large loops rely on verifier bounded-loop acceptance and `can_loop`. Address-space casting availability controls whether the program is meaningful or skipped.

## Test/Build Signals
Success is loadable BPF, `skip == false` on supported targets, non-null `htab_for_user`, and userspace validation of inserted/replaced hash-table contents.
