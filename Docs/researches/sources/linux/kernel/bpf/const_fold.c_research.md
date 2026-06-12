# Research: sources/linux/kernel/bpf/const_fold.c

## Purpose

`const_fold.c` performs verifier-side constant propagation and branch pruning. It computes known constant register values at each instruction, records compact constant metadata in `env->insn_aux_data[]`, and rewrites conditional branches with statically known outcomes into unconditional jumps to remove dead CFG edges before liveness analysis.

## Important APIs/Data Structures

- `enum const_arg_state`: tracks unvisited, unknown, constant, map pointer, map value, and subprogram pointer states.
- `struct const_arg_info`: per-register lattice value with state, map index, and value/offset.
- `bpf_compute_const_regs(struct bpf_verifier_env *env)`: fixed-point forward dataflow pass over reverse postorder.
- `bpf_prune_dead_branches(struct bpf_verifier_env *env)`: evaluates constant conditional jumps, rewrites them with `BPF_JMP_A()`, and recomputes postorder if changed.
- `env->insn_aux_data[i].const_reg_mask`, `const_reg_map_mask`, `const_reg_subprog_mask`, and `const_reg_vals[]`: persisted pass output.

## Control Flow

`bpf_compute_const_regs()` allocates a per-instruction register-state matrix initialized to `CONST_ARG_UNVISITED`, then marks every subprogram entry register as unknown. It iterates instructions in reverse postorder until `const_reg_join()` reaches a fixed point. For each instruction, it copies input state to output state, applies `const_reg_xfer()`, and joins the result into every successor returned by `bpf_insn_successors()`.

The transfer function tracks a conservative subset of operations: immediate and register moves, sign-extending moves, constant add/sub/and, zero-producing ands, `ldimm64` constants, pseudo function pointers, map pointers, map-value pointers and offsets, and direct reads from read-only map values through `map_direct_value_addr`/`bpf_map_direct_read()`. Calls and packet load variants clear R0-R5. Atomic operations invalidate affected return or source/destination registers.

After convergence, only 32-bit constants are recorded in `const_reg_mask`; map pointer and subprog pointer facts are recorded in separate masks with their index/id in `const_reg_vals[]`. `bpf_prune_dead_branches()` uses these saved values to evaluate non-`may_goto` conditional jumps, normalizes `BPF_JMP32` operands through signed 32-bit casts, rewrites known outcomes, frees stale postorder, and recomputes CFG postorder.

## Dependencies

This file depends on `bpf_insn_successors()` and postorder data computed by `cfg.c`, verifier auxiliary metadata for maps and pseudo loads, BPF instruction decoding macros, map APIs for read-only direct reads, and `bpf_compute_postorder()` after CFG mutation.

## Integration Points

The pass feeds later verifier optimizations and liveness by removing impossible branch edges. It also records constant map/subprogram pointer facts in instruction aux data for verifier logic that can benefit from compile-time-known arguments. It relies on CFG postorder being available and updates it when branches are rewritten.

## Risks

The analysis is intentionally conservative and only tracks a small operation subset; missed constants reduce pruning but should not affect correctness. Direct map-value folding is safe only for read-only maps with direct-read support and explicitly excludes instruction-array maps. The fixed-point loop can revisit until stable; malformed successor metadata would affect convergence or propagation. Branch rewriting mutates `prog->insnsi`, so all dependent CFG data must be refreshed consistently.

## Test/Build Signals

Tests should cover constant moves, sign-extending moves, arithmetic preservation/loss, map-value constant reads, calls clearing argument registers, atomic invalidation, subprogram entries, branch pruning for register/immediate and register/register jumps, `BPF_JMP32` signed comparisons, no pruning for `may_goto`, and postorder recomputation after mutation. Build depends on verifier and map direct-read APIs.
