# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_precision.c

## Purpose
This file validates verifier precision backtracking across unary operations, endian conversions, atomic operations, loop checkpoints, conditional comparisons, LSM return constraints, and map-value atomics. It is mainly a log-based regression suite for `mark_precise` behavior.

## Important APIs/Data Structures
The file declares `precision_map`, a one-entry array map with `__u64` values. It uses optional raw tracepoint programs, LSM socket-connect programs, `__log_level(2)`, `__msg`, and `__not_msg`. Raw atomic instructions are encoded with `BPF_ATOMIC_OP` for fetch-add, xchg, fetch-or/and/xor, cmpxchg, load-acquire, and store-release where available.

## Control Flow
Early programs perform negation and endian/bswap operations, then use the value in frame-pointer arithmetic to force precision marking. Later programs test load-acquire/store-release precision through stack slots, loop checkpoint backtracking when first and last indexes are equal, and comparisons involving `r10`. LSM cases verify that precision tracks negated return values into the required `[-4095, 0]` range. Atomic cases ensure fetched values and reread stack/map slots are tracked precisely without falling back to all-scalar precision.

## Dependencies
The tests depend on verifier log output, CPU/compiler gates for newer instructions, BPF atomic instruction support, map lookup helper modeling, and LSM return-range checking.

## Integration Points
This file integrates with multiple verifier surfaces: raw tracepoint load, LSM program return validation, map-value atomics, and log-message validation. `__not_msg("falling back to forcing all scalars precise")` is an explicit integration point with precision algorithm quality, not merely correctness.

## Risks
These tests are fragile by design. Verifier checkpoint heuristics, log wording, instruction selection, and architecture feature guards can all change expected output. The tests also include comments warning that some log anchoring is sensitive to verifier checkpointing.

## Test/Build Signals
Expected signals are successful loads with precise `mark_precise` log chains and absence of fallback precision messages in selected atomic-map cases. Negative LSM cases should fail with program-exit return-range diagnostics.
