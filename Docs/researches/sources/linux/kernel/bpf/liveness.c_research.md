# Research: sources/linux/kernel/bpf/liveness.c

## Purpose

`liveness.c` implements verifier data-flow analyses for BPF register liveness and stack-slot liveness. Its results are stored in verifier auxiliary state and are used to determine which registers or stack slots are live before instructions, including stack slots reachable through frame-pointer-derived arguments passed across subprograms and callbacks.

The file has two related analyses. First, it computes stack use/def and live-before masks across function instances keyed by call depth and callsite. Second, it computes conventional live register sets for each instruction using successor relationships. The stack analysis includes a forward argument-tracking phase to discover stack accesses through pointers, then a backward fixed-point phase to compute live-before masks.

## Important APIs and Data Structures

- `struct per_frame_masks` stores `may_read`, `must_write`, and `live_before` bitmasks for one frame at one instruction.
- `struct func_instance` represents a subprogram instance keyed by `(callsite, depth)` and stores per-frame mask arrays.
- `struct live_stack_query` caches the instance chain for answering stack-slot liveness queries from a verifier state.
- `struct bpf_liveness` owns the function-instance hashtable, live-stack query cache, and analysis complexity counter.
- Public stack-liveness entry points:
  - `bpf_stack_liveness_init()`
  - `bpf_stack_liveness_free()`
  - `bpf_live_stack_query_init()`
  - `bpf_stack_slot_alive()`
  - `bpf_compute_subprog_arg_access()`
- Control-flow helper: `bpf_jmp_offset()` and `bpf_insn_successors()`.
- Argument tracking: `struct arg_track`, `enum arg_track_state`, `MAX_ARG_OFFSETS`, `MAX_ARG_SPILL_SLOTS`, and helpers such as `arg_track_join()`, `arg_track_xfer()`, `fill_from_stack()`, and `spill_to_stack()`.
- Stack access recording: `record_stack_access_off()`, `record_stack_access()`, `record_imprecise()`, `record_load_store_access()`, and `record_call_access()`.
- Subprogram recursion: `compute_subprog_args()`, `analyze_subprog()`, `call_instance()`, `merge_instances()`, and `update_instance()`.
- Register liveness: `struct insn_live_regs`, `compute_insn_live_regs()`, and `bpf_compute_live_registers()`.

## Control Flow

Initialization allocates `env->liveness` and initializes the function-instance hash table. Each `func_instance` is created lazily by `call_instance()`, using subprogram start instruction as the key for depth zero and the call instruction as the key for deeper frames.

Instruction successors are computed by `bpf_insn_successors()`. It uses a small opcode table to decide fallthrough and branch successors, supports `ldimm64` two-instruction width, returns precomputed jump-table successors when present, and otherwise fills a reusable two-entry successor array in `env->succ`.

Stack liveness begins in `bpf_compute_subprog_arg_access()`. It allocates per-subprogram analysis info and `env->callsite_at_stack`, then analyzes subprograms in reverse topological order. For each relevant call chain, `analyze_subprog()` calls `compute_subprog_args()` to run a forward fixed-point dataflow over registers and modeled stack spill slots. Entry state marks R10 as the current frame pointer and optionally propagates R1-R5 from the caller.

`arg_track_xfer()` is the transfer function. It tracks FP-derived values through 64-bit moves and simple add/sub offset changes, degrades precision for destructive ALU operations, models spill/fill through stack slots, clears caller-saved registers on calls, handles atomic operations, and conservatively resets or imprecisely propagates state when exact identity is lost. Merge points use `arg_track_join()` and a lattice that moves from precise frame/offset, to known-frame imprecise offset, to fully imprecise frame mask.

After convergence, `compute_subprog_args()` records actual stack reads/writes for load/store and helper/kfunc calls. Helper and kfunc stack access sizes come from verifier call-summary helpers. Unknown or imprecise accesses are conservative: they may mark all stack slots in one or more frames as read. Callsites store modeled stack state into `env->callsite_at_stack` so callees can reload parent-frame stack state.

`analyze_subprog()` recurses into subprogram calls and known callback helpers such as `bpf_loop`, `bpf_for_each_map_elem`, `bpf_find_vma`, and `bpf_user_ringbuf_drain`. It constructs callee entry arguments from caller state, skips callees without FP-derived args, enforces `MAX_CALL_FRAMES`, and pulls callee entry liveness back to the caller callsite. Reused instances are analyzed into a fresh temporary instance and merged so `may_read` is unioned while `must_write` is intersected. `update_instance()` then computes stack `live_before` masks to a fixed point using `(successor live_before minus must_write) union may_read`.

`bpf_live_stack_query_init()` maps a verifier state to a chain of function instances and callsites. `bpf_stack_slot_alive()` answers whether a half-stack slot is alive at the current instruction or across outer callsites, using callback-specific "before callsite" behavior and normal-call "after callsite" behavior. Missing instance information returns true conservatively.

Register liveness runs from `bpf_compute_live_registers()`. It computes per-instruction register use/def, invokes the stack/subprogram argument analysis first, then performs a backward fixed-point over CFG postorder: `out` is the union of successor `in`, and `in` is `(out & ~def) | use`. Results are written into `env->insn_aux_data[i].live_regs_before`.

## Dependencies

This file depends on verifier state and CFG structures (`bpf_verifier_env`, subprogram metadata, postorder arrays, jump tables, instruction aux data, call summaries, and logging), BPF instruction encoding helpers, BTF/call metadata for helper and kfunc stack access, hash tables, jhash, sort, slab allocation, and stack-slot mask operations (`spis_t` and helpers). It assumes the verifier has already built CFG metadata and subprogram topology.

## Integration Points

- The verifier calls `bpf_compute_live_registers()` to populate per-instruction live-register state and trigger stack argument access analysis.
- Stack pruning and state comparison paths can call `bpf_live_stack_query_init()` and `bpf_stack_slot_alive()` to decide whether stack slots matter at a given verifier state.
- Helper and kfunc metadata integrate through `bpf_get_call_summary()`, `bpf_helper_stack_access_bytes()`, and `bpf_kfunc_stack_access_bytes()`.
- Callback-aware analysis integrates with helper recognition via `bpf_calls_callback()` and `find_callback_subprog()`.
- Debug output integrates with verifier logging under `BPF_LOG_LEVEL2`, including per-instance stack use/def and live-register dumps.

## Risks

- The analysis is intentionally conservative in many imprecise cases. Over-reporting liveness preserves correctness but can reduce verifier pruning and increase verification cost.
- Under-reporting stack reads or over-reporting guaranteed writes would be dangerous because dead stack state could be discarded incorrectly.
- Function-instance identity by callsite and depth must remain aligned with verifier subprogram state and callback semantics. Mismatches affect cross-frame stack liveness.
- The recursive subprogram analysis has a hard complexity limit of 10000 invocations; programs near this limit can fail with `-E2BIG`.
- Arg tracking has bounded precision (`MAX_ARG_OFFSETS` of four). More offsets degrade to imprecise state and may mark broad stack usage.
- Successor computation must correctly handle jump tables, `ldimm64`, conditional jumps, exits, and calls. Incorrect successors corrupt both stack and register liveness fixed points.
- The callback-subprogram mapping is helper-specific. New callback helpers need updates here or stack liveness through callback context may be missed or conservatively handled.

## Test and Build Signals

- Build coverage depends on verifier internals providing `spis_t`, CFG postorder, call summaries, callback recognition, and stack access summary helpers.
- Debug validation is available through `BPF_LOG_LEVEL2`, which prints argument tracking, stack use/def per instance, and live registers before instructions.
- Useful tests should cover straight-line code, branches and loops, `ldimm64`, jump-table successors, subprogram calls with FP-derived arguments, nested calls up to frame limits, callback helpers with context pointers, imprecise pointer arithmetic, spills/fills across stack slots, helper and kfunc stack reads/writes, atomics, and cases where dead stack stores should be pruned safely.
- Regression signals include unexpected verifier complexity failures, changed pruning behavior, missing live-register bits before calls/exits, and changed stack-slot-alive answers under logging.
