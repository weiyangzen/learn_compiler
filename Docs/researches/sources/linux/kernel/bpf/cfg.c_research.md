# Research: sources/linux/kernel/bpf/cfg.c

## Purpose

`cfg.c` builds and validates verifier control-flow graph metadata for BPF programs. It rejects invalid control flow, records branch/prune points, models hidden abnormal exits, builds jump tables for indirect jumps, computes per-subprogram postorder, and computes strongly connected components for loop and callback analysis.

## Important APIs/Data Structures

- `bpf_check_cfg(struct bpf_verifier_env *env)`: non-recursive DFS validator for instruction reachability, jump bounds, back edges, `ldimm64` alignment, exception callback reachability, and subprogram effect propagation.
- `bpf_compute_postorder(struct bpf_verifier_env *env)`: fills `env->cfg.insn_postorder` and `subprog_info[*].postorder_start` for later dataflow passes.
- `bpf_compute_scc(struct bpf_verifier_env *env)`: iterative Tarjan/Pearce-style SCC pass that writes `env->insn_aux_data[*].scc` and allocates `env->scc_info`.
- `bpf_iarray` plus helpers `bpf_iarray_realloc()` and `bpf_copy_insn_array_uniq()`: compact counted arrays used as successor lists and indirect jump tables.
- `env->cfg.insn_state`, `env->cfg.insn_stack`, `env->insn_aux_data[t].jt`, and `env->subprog_info`: the main verifier-side state mutated by this file.

## Control Flow

`bpf_check_cfg()` allocates `insn_state` and `insn_stack`, seeds instruction 0, and repeatedly calls `visit_insn()` on the top DFS stack entry. `visit_insn()` classifies each instruction into fall-through, conditional branch, unconditional branch, helper/kfunc call, bpf-to-bpf call, indirect `gotox`, exit, or abnormal-return instruction. It delegates edge insertion to `push_insn()`, which marks tree, branch, forward, cross, or back edges and rejects back edges for non-`bpf_capable` programs.

Function calls always add a fall-through edge, and bpf-to-bpf calls optionally add a branch edge to the callee. Helper and kfunc calls are inspected for side effects: packet-data changes and sleepability are marked on the containing subprogram and later merged from callee to caller. Tail calls and `LD_ABS`/`LD_IND` get synthetic jump-table-like entries that model a hidden exit to the containing subprogram's `exit_idx`.

Indirect `BPF_JA | BPF_X` control flow uses instruction-array maps as jump-table sources. `jt_from_map()` copies translated offsets out of map values, `jt_from_subprog()` combines relevant maps, and `create_jt()` enforces that every target remains inside the current subprogram.

After validation, `bpf_compute_postorder()` walks each subprogram through `bpf_insn_successors()`. `bpf_compute_scc()` then scans all instructions with an explicit DFS stack, maintaining preorder/lowlink arrays and only assigning nonzero SCC ids to multi-node SCCs, self-loops, and callback-calling instructions.

## Dependencies

This file depends on verifier structures and helpers from `<linux/bpf_verifier.h>`, instruction decoding from `<linux/bpf.h>`/`<linux/filter.h>`, and sorting from `<linux/sort.h>`. It calls verifier helpers such as `bpf_find_containing_subprog()`, `mark_prune_point()`, `mark_jmp_point()`, `mark_force_checkpoint()`, `bpf_get_helper_proto()`, `bpf_fetch_kfunc_arg_meta()`, and `bpf_insn_successors()`.

## Integration Points

The output is consumed by later verifier passes: postorder drives dataflow passes such as constant propagation, SCC ids identify loops/callback cycles, and prune/jump/checkpoint markings influence state exploration. Program-level flags `prog->aux->changes_pkt_data` and `prog->aux->might_sleep` are derived from subprogram marks here. Indirect jump metadata is stored in `env->insn_aux_data[t].jt` for successor queries and future verification.

## Risks

Jump-table handling trusts all instruction-array maps in `env->insn_array_maps` until `create_jt()` filters by subprogram range, so stale or misclassified map metadata can reject otherwise valid programs or accept wrong targets if upstream metadata is wrong. Back-edge behavior differs for privileged and unprivileged programs. The DFS uses fixed-size arrays sized to `prog->len`; missed stack bound checks would be severe, though current push paths check `cur_stack`. The SCC pass iterates all instruction indices, so it assumes CFG validation or successor generation handles unreachable and special second-half `ldimm64` slots coherently.

## Test/Build Signals

Build coverage comes from compiling `kernel/bpf/cfg.c` with verifier definitions available. Runtime signals are verifier log messages such as `jump out of range`, `back-edge`, `unreachable insn`, and `jump into the middle of ldimm64`. Focused tests should cover bpf-to-bpf calls, callback helpers, open-coded iterators, tail calls, `LD_ABS`/`LD_IND`, indirect jump tables, cross-subprogram table rejection, constant-size programs near stack limits, and loop/SCC classification.
