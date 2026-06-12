# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/reg_bounds.c

## Purpose
This large selftest is a model-based verifier regression suite for BPF register range refinement. It generates BPF instruction sequences for range comparisons, parses verifier logs, simulates expected register states in user space, and compares actual verifier-inferred bounds against the model across signed/unsigned 64-bit and 32-bit domains.

## Important APIs/data structures
- `enum num_t` represents `U64`, `U32`, `S64`, and `S32`; `enum op` represents comparison operators `<`, `<=`, `>`, `>=`, `==`, and `!=`.
- `struct range` stores min/max pairs; `struct reg_state` stores verifier-like register bounds across all numeric domains plus validity.
- Range helpers include casting, intersection/union, comparison feasibility, branch-taken detection, and refinement (`range_refine`, `reg_state_cond`, `sim_case`).
- `struct case_spec` describes whether generated instructions set up/compare subregisters and signedness.
- `load_range_cmp_prog()` emits raw BPF instructions and captures verifier logs; `parse_range_cmp_log()` and `parse_reg_state()` recover actual verifier states.
- `struct ctx` stores generated seed values/ranges, failure limits, random settings, and progress counters.

## Control flow
For a single case, `verify_case_op()` simulates expected true/false branch register states, emits and loads a generated comparison program, parses verifier log states at marked branch positions, and compares actual versus expected states. `verify_case_opt()` wraps all operators for a given range pair and optionally creates a selftest subtest name. Generated suites build deterministic seed values/ranges, then validate range-vs-constant and range-vs-range combinations for every initial and comparison numeric-domain pairing. Entry points such as `test_reg_bounds_gen_consts_u64_u64()` and `test_reg_bounds_gen_ranges_s32_s32()` split the suite for parallel execution.

## Dependencies
Requires raw BPF instruction loading, verbose verifier logs large enough for parsing, `test_progs` environment/verbosity globals, and kernel verifier output formatting compatible with the parser. Generated tests only run when `SLOW_TESTS=1`; otherwise they skip. Environment variables `REG_BOUNDS_MAX_FAILURE_CNT`, `REG_BOUNDS_RAND_CASE_CNT`, and `REG_BOUNDS_RAND_SEED` tune failure limits and randomized coverage.

## Integration points
This file is both a user-space reference model and a verifier-log parser. It integrates deeply with the BPF verifier's textual register-state output and with the selftest runner's subtest/verbosity/progress reporting. It does not depend on a generated skeleton.

## Risks
The parser is fragile by design: verifier log wording or state formatting changes can break tests even if verifier behavior is correct. The model must mirror kernel verifier range logic exactly; any mismatch can be either a kernel bug or model bug. Full generated suites are expensive and gated behind `SLOW_TESTS=1`.

## Test/build signals
Build requires BPF instruction macros and local typedef conflict avoidance to compile cleanly. Runtime pass for each generated entry requires all emitted programs to load, logs to parse, and actual false/true branch register states to match modeled expectations. Without `SLOW_TESTS=1`, generated entries report skipped.
