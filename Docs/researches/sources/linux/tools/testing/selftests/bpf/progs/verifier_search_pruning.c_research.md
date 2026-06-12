# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_search_pruning.c

## Purpose
This file is a verifier regression suite for search pruning, verifier state equality, liveness screening, stack write tracking, and precision preservation across pruning checkpoints. It ensures the verifier does not skip unsafe branches or merge pointer/scalar states too aggressively.

## Important APIs/Data Structures
It defines `struct test_val` with an index and `foo[MAX_ENTRIES]`, plus two hash maps: `map_hash_48b` with structured values and `map_hash_8b` with 64-bit values. Tests use helpers including `bpf_map_lookup_elem`, `bpf_ktime_get_ns`, and `bpf_get_prandom_u32`. Metadata includes `BPF_F_ANY_ALIGNMENT`, `BPF_F_TEST_STATE_FREQ`, privileged/unprivileged expectations, and exact verifier log messages.

## Control Flow
The first tests return either a scalar read from a map or a stack pointer to catch pointer/scalar confusion during state equality. Other tests create branches whose conditions convey no useful information, then rely on the verifier to still inspect reads from `r0`, invalid memory stores through scalar pointers, uninitialized stack reads, and variable-length map-value accesses. Precision tests spill/fill 32-bit values, create pruning points with helper calls and redundant instructions, then perform map-value arithmetic or division by zero to ensure precise backtracking was not lost. `short_loop1` uses an explicit raw `BPF_JSET` instruction to force loop checkpoint behavior.

## Dependencies
The file depends on `<linux/bpf.h>`, kernel filter instruction definitions, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. Several tests depend on exact verifier behavior for privileged versus unprivileged stack reads and pointer leakage.

## Integration Points
It integrates with socket, lwt, tracepoint, and kprobe program-type verifier paths. The tests touch generic verifier state pruning logic, map-value bounds checking, stack-slot initialization tracking, and bounded-loop verification.

## Risks
The file intentionally relies on subtle verifier internals, making it sensitive to state-equivalence, liveness, or precision-tracking refactors. Expected log messages like `R0 unbounded memory access`, `R6 invalid mem access 'scalar'`, and `BPF program is too large.` should be updated only when the verifier behavior is intentionally changed.

## Test/Build Signals
Signals include expected acceptance for pointer-return behavior in privileged mode, expected unprivileged rejections for pointer leaks and uninitialized stack reads, and expected failures for unsafe memory access or excessive loop exploration. A successful run proves the verifier checks all relevant branches despite pruning opportunities.
