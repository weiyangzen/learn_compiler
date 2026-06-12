# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_htab_asm.c

## Purpose
Builds the arena hash table test in forced-assembly mode to cover the alternate implementation path.

## Important APIs/Data Structures
Defines `BPF_ARENA_FORCE_ASM`, renames `arena_htab_llvm` to `arena_htab_asm`, and includes `arena_htab.c`.

## Control Flow
There is no standalone runtime logic; preprocessing reuses the full `arena_htab.c` program with forced ASM helpers and the exported program name changed.

## Dependencies
Depends entirely on `arena_htab.c` and the headers it includes, plus the `BPF_ARENA_FORCE_ASM` configuration path in `bpf_arena_htab.h`.

## Integration Points
Integrates the same arena hash-table selftest coverage with a second compiled variant for ASM-based address-space operations.

## Risks
Because it includes another C file, changes in `arena_htab.c` affect this variant directly. Macro ordering must remain before the include.

## Test/Build Signals
Success is a buildable generated BPF object exposing `arena_htab_asm` and passing the same arena hash-table runtime validations as the LLVM variant.
