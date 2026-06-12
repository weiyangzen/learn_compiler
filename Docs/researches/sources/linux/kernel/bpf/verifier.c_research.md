# Research: sources/linux/kernel/bpf/verifier.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_44af08bea403_0001: lines 1-8670
- chunk_e23567d1f9bb_0002: lines 8671-17317
- chunk_00ba22108ef0_0003: lines 17318-20203

## Synthesized Findings

### chunk_44af08bea403_0001 lines 1-8670

# Chunk Research: chunk_44af08bea403_0001

Source: `sources/linux/kernel/bpf/verifier.c`  
Line range: 1-8670

## Scope And Role

This chunk is the opening half of the Linux eBPF verifier implementation. It establishes the verifier's core state model and a large portion of the static analysis engine used by later instruction-walking code. The code here covers verifier logging, register and stack state initialization/copying, reference/lock/IRQ resource tracking, subprogram and kfunc discovery, scalar bounds propagation, stack spill/fill tracking, direct memory access validation, special BTF/kptr/RCU trust handling, dynptr/iterator/IRQ stack-object lifecycle checks, and the beginning of helper argument validation.

The chunk stops inside `check_func_arg()`, immediately after entering the `ARG_PTR_TO_SPIN_LOCK` case and before the `BPF_FUNC_spin_unlock` branch body. Helper-call checking, return-value modeling, BPF-to-BPF calls, kfunc call checking, instruction simulation, CFG verification, and top-level `bpf_check()` orchestration are expected in later chunks.

## APIs And Entry Points Visible In This Chunk

- Global verifier tables/state:
  - `bpf_verifier_ops[]` maps `BPF_PROG_TYPE()` entries from `linux/bpf_types.h` to program-type verifier ops.
  - `bpf_global_percpu_ma` and `bpf_global_percpu_ma_set` declare global percpu allocator state.
  - `btf_vmlinux` is the global kernel BTF handle used by BTF/kfunc validation.
  - `bpf_verifier_lock` and `bpf_percpu_ma_lock` serialize verifier/percpu allocator operations.
- Exported or externally visible helpers in this chunk:
  - `bpf_subprog_is_global()`, `bpf_mark_subprog_exc_cb()`, `bpf_is_sync_callback_calling_insn()`, `bpf_is_async_callback_calling_insn()`, `bpf_is_may_goto_insn()`.
  - `bpf_free_verifier_state()`, `bpf_copy_verifier_state()`, `bpf_explored_state()`, `bpf_free_backedges()`.
  - `bpf_is_reg64()`, `bpf_verbose_insn()`, `bpf_bt_sync_linked_regs()`, `mark_chain_precision()`, `bpf_mark_reg_unknown_imprecise()`, `bpf_mark_reg_not_init()`.
  - Subprogram/kfunc helpers: `bpf_find_containing_subprog()`, `bpf_find_subprog()`, `bpf_get_kfunc_addr()`, `bpf_free_kfunc_btf_tab()`, `bpf_add_kfunc_call()`, `bpf_prog_has_kfunc_call()`.
  - `bpf_map_is_rdonly()` is used by map-value access and constant-string handling.
- Important static APIs:
  - State stack: `push_stack()`, `pop_stack()`, `push_async_cb()`, `copy_func_state()`, `grow_stack_state()`, `copy_reference_state()`, `resize_reference_state()`.
  - Resource tracking: `acquire_reference()`, `release_reference_state()`, `find_reference_state()`, `acquire_lock_state()`, `release_lock_state()`, `find_lock_state()`, `acquire_irq_state()`, `release_irq_state()`.
  - Subprogram/kfunc setup: `add_subprog()`, `add_subprog_and_kfunc()`, `check_subprogs()`, `sort_subprogs_topo()`, `check_max_stack_depth()`.
  - Register modeling: `__mark_reg_known()`, `__mark_reg_const_zero()`, `mark_ptr_not_null_reg()`, `reg_bounds_sync()`, many `deduce_bounds_*()` functions, `mark_btf_ld_reg()`, `init_reg_state()`, `init_func_state()`.
  - Stack/memory validation: `check_stack_write()`, `check_stack_read()`, `check_stack_range_initialized()`, `check_mem_access()`, `check_load_mem()`, `check_store_reg()`, `check_atomic()`, `check_helper_mem_access()`.
  - BTF/kptr/trust validation: `check_ptr_to_btf_access()`, `check_ptr_to_map_access()`, `check_map_kptr_access()`, `map_kptr_match_type()`, `btf_ld_kptr_type()`, `is_trusted_reg()`, `in_rcu_cs()`.
  - Special object lifecycle: `process_spin_lock()`, `process_timer_func()`, `process_kptr_func()`, `process_dynptr_func()`, `process_iter_arg()`, `process_iter_next_call()`, IRQ flag mark/unmark helpers.
  - Helper argument checking begins with `check_reg_type()`, `check_func_arg_reg_off()`, `check_reg_const_str()`, `get_constant_map_key()`, and partial `check_func_arg()`.

## Control Flow

- The file starts with a long verifier design comment describing two-phase verification: structural/CFG validation, then path-sensitive instruction simulation with register and stack state updates.
- Subprogram discovery flow:
  - `add_subprog_and_kfunc()` adds main subprogram at offset 0, scans all instructions for BPF-to-BPF calls, pseudo function references, and pseudo kfunc calls, requires capability for such calls, records kfunc descriptors, discovers BTF-declared exception callbacks, and appends a fake end subprogram.
  - `check_subprogs()` validates that jumps do not leave their containing subprogram, records tail-call and legacy `LD_ABS/LD_IND` usage, and requires each subprogram to end in `exit` or unconditional jump.
  - `sort_subprogs_topo()` walks reachable instruction postorder per subprogram to produce a leaf-first topological order and rejects recursive pseudo calls.
  - `check_max_stack_depth()` walks call graphs from main and async callbacks, accounts for private-stack support, tail-call interactions, exception-callback restrictions, and `MAX_CALL_FRAMES`/`MAX_BPF_STACK` limits.
- State exploration flow:
  - Branch states are cloned with `push_stack()` and restored with `pop_stack()`, preserving verifier log positions for speculative paths.
  - `push_async_cb()` creates a fresh verifier state for async callbacks rather than copying the caller state.
  - Explored states are hashed by instruction index and callsite for pruning/loop handling.
- Register and scalar flow:
  - Register state is initialized as `NOT_INIT`, with frame pointer `R10` set to `PTR_TO_STACK`.
  - Source/destination register validation in `__check_reg_arg()` handles unreadable registers, read-only frame pointer, caller-saved clobbering, and ALU32 zero-extension tracking.
  - Scalar range logic uses signed/unsigned 32-bit and 64-bit bounds plus `tnum`; sync/deduction functions refine or reset bounds and run sanity checks.
  - Precision tracking uses jump history and linked-register packing so later backtracking can force exact scalar values when needed.
- Stack flow:
  - Fixed-offset stack writes can save scalar/pointer register state as spills, mark zero slots, destroy dynptrs, scrub special slots, and set nospec metadata when stack content could create Spectre risk.
  - Variable-offset stack writes/reads use conservative range marking and initialization checks rather than exact spill/fill restoration.
  - Reads from spilled scalar or pointer slots restore register state when safe; partial pointer reads are rejected for unprivileged callers.
  - `check_stack_range_initialized()` is the shared helper/kfunc stack-buffer validator and can operate in raw/uninitialized output mode for selected helper arguments.
- Memory access flow:
  - `check_mem_access()` dispatches by base pointer type: map key/value, `PTR_TO_MEM`, context, stack, packet, flow keys, sockets, tracepoint buffers, BTF IDs, map pointer structs, generic buffers, and arena pointers.
  - Each path validates alignment, fixed/variable offsets, min/max bounds, mutability, pointer-leak restrictions, and updates destination register type/bounds on reads.
  - Atomic memory instructions are split into read-modify-write, acquire-load, and release-store forms; unsupported sizes/opcodes and pointer leaks into memory are rejected.
- Special object flow:
  - Dynptr setup validates stack slot alignment, writes 16 bytes, marks two stack slots, assigns IDs, acquires references for refcounted dynptr types, and invalidates slices/clones on destruction.
  - Iterators are stack objects with reference IDs and BTF identity. `process_iter_next_call()` forks verifier state to model NULL and non-NULL iterator returns and widens imprecise scalars to prove loop convergence.
  - IRQ flags are stack-tracked single-slot objects that acquire an IRQ reference and enforce restore ordering through `active_irq_id`.
  - Spin/res locks use reference-state entries and `active_lock_id`/`active_lock_ptr` to prevent double locking and out-of-order unlock.
- Helper argument flow:
  - `check_func_arg()` reads the appropriate argument register, rejects pointer leaks for `ARG_ANYTHING`, resolves map-value argument types, checks compatible register classes and BTF IDs, validates offsets, records release/ref metadata, and begins the per-argument-kind switch.
  - Visible switch cases handle const map pointer consistency, map key/value memory validation, percpu BTF return metadata, and the start of spin-lock helper processing.

## State And Data Models

- `struct bpf_verifier_stack_elem` is the DFS work stack node containing a full `bpf_verifier_state`, target instruction, previous instruction, next pointer, and saved log position.
- `struct bpf_call_arg_meta` accumulates helper-call metadata: map descriptor, raw memory mode, packet access permission, release register, memory sizes, max size bounds, reference IDs, dynptr IDs, BTF return info, kptr field, and constant map key.
- `struct bpf_kfunc_meta`, `struct bpf_kfunc_btf`, and `struct bpf_kfunc_btf_tab` model kfunc BTF/prototype/flag/module resolution.
- Verifier state tracks:
  - Current frame array, current frame index, branch counts, parent state, instruction history, callback/may-goto depth, sleepable state.
  - `refs[]` entries for pointer references, locks, res locks, IRQ state, and active lock/IRQ summary fields.
  - Per-function register array and dynamically grown stack slots.
- Register state tracks:
  - Type and modifiers such as `PTR_MAYBE_NULL`, `PTR_UNTRUSTED`, `PTR_TRUSTED`, `MEM_RCU`, `MEM_ALLOC`, `MEM_PERCPU`, `MEM_RDONLY`, dynptr type flags, and non-owning refs.
  - Fixed offset, `tnum` variable offset, signed/unsigned min/max bounds for 64-bit and 32-bit views.
  - Pointer backing metadata: map pointer/UID, BTF and BTF ID, mem size, dynptr/iterator/IRQ substate, `id`, `ref_obj_id`, precision, frame number, and subregister-def index.
- Stack slot state uses byte-level `slot_type` values including invalid, poison, misc, zero, spill, dynptr, iterator, and IRQ flag. Special stack objects occupy whole slots and have paired spilled register metadata.
- Program auxiliary state is updated for max packet/context/tracepoint/buffer accesses, kfunc descriptor tables, subprogram info, tail-call reachability, and JIT private-stack use.

## Dependencies

- Kernel BPF core headers and helpers: `linux/bpf.h`, `linux/bpf_verifier.h`, `linux/filter.h`, `linux/bpf-cgroup.h`, `linux/bpf_lsm.h`, `linux/bpf_mem_alloc.h`, `net/xdp.h`.
- BTF and kfunc support: `linux/btf.h`, `uapi/linux/btf.h`, `btf_*()` helpers, `BTF_ID*` macros, vmlinux/module BTF lookup, `btf_kfunc_flags()`, `btf_distill_func_proto()`.
- Map and program operations: `struct bpf_map`, `map->ops`, `map_direct_value_addr`, `bpf_map_flags_to_cap()`, program-type verifier ops such as `is_valid_access`, `convert_ctx_access`, and `btf_struct_access`.
- Verifier support utilities outside this chunk include `reg_type_str()`, `type_is_*()` helpers, `bpf_func()`, `cur_regs()`, `subprog_info()`, `mark_*_scratched()`, `bpf_push_jmp_history()`, `bpf_mark_chain_precision()`, `verbose_linfo()`, `verifier_bug()`, and CFG/postorder state.
- External subsystems used for access validation include socket access helpers, LSM return ranges, kptr/BTF record helpers, map field metadata, JIT feature checks, module refcounting, kallsyms lookup, and architecture atomic/private-stack support.

## Risks And Edge Cases

- This chunk is security-critical: incorrect pointer-type transitions, offset checks, or stack initialization checks can permit kernel memory disclosure, arbitrary writes, or unsafe helper/kfunc invocation.
- Pointer leak controls are spread across memory writes, helper arguments, atomic operations, stack reads, and BTF access. New pointer types must be audited across all dispatch switches.
- Stack handling is subtle because byte-level slots can represent spills, zeroes, poison, dynptrs, iterators, and IRQ flags. Partial writes deliberately destroy special state; missed destruction can leave stale references or invalid aliases.
- Refcounted dynptr and iterator handling relies on `ref_obj_id` consistency. Overwriting referenced dynptrs is only allowed when another clone with the same reference remains, which is easy to break if new clone/release paths are added elsewhere.
- Lock and IRQ state enforce ordering using compact active IDs/pointers and the refs array. Out-of-order release logic depends on preserving refs order for IRQ states.
- Scalar bounds and tnum propagation have many corner cases around signed/unsigned conversion, 32-bit subregister writes, constant spills/fills, and precision backtracking. Over-pruning can accept unsafe programs; over-widening can reject safe ones.
- Iterator loop convergence is intentionally heuristic. It may reject safe programs that require imprecise scalar distinctions across iterations, and it relies on iterator implementations guaranteeing eventual stable NULL.
- BTF trust/RCU decisions are policy-heavy and partly allowlist based until compiler type-tag support is available. Misclassified trusted/RCU fields can affect helper/kfunc safety.
- Kfunc setup depends on BTF FDs, module lifetimes, kallsyms, GPL/JIT support, and sorted descriptor tables. Error deferral for `func_id == 0` means later dead-code elimination/checking must catch invalid surviving calls.
- The chunk contains multiple privileged/unprivileged branches (`allow_ptr_leaks`, `bpf_capable`, `bypass_spec_v1/v4`, `allow_uninit_stack`). Any caller that sets these incorrectly changes verifier acceptance substantially.

## Unresolved Cross-Chunk References

- `check_func_arg()` is incomplete at the line cutoff. The rest of its switch, helper-specific side effects, and return behavior continue in the next chunk.
- Forward declarations defined later include `release_reference_nomark()`, `release_reference()`, `invalidate_non_owning_refs()`, `in_rbtree_lock_required_cb()`, `ref_set_non_owning()`, `in_sleepable_context()`, `non_sleepable_context_description()`, `can_elide_value_nullness()`, `is_*_callback_calling_kfunc()`, `is_bpf_throw_kfunc()`, `is_bpf_wq_set_callback_kfunc()`, and `is_task_work_add_kfunc()`.
- Main verifier orchestration is not visible here: `bpf_check()`, CFG construction, instruction loop, conditional branch refinement, helper-call execution, kfunc argument checking, subprogram call setup/exit, pruning, dead-code elimination, and final JIT/fixup preparation must be covered by later chunks.
- Several helper functions/macros used throughout are external to this file or later in it: register type formatting, BTF record matching, packet pointer refinement, state equivalence/pruning, Spectre sanitization, map compatibility checks, kfunc special lists, and actual release/reference invalidation behavior.
- The top-level comment mentions first-pass DAG checks and path descent limits, but the implementation for graph traversal and instruction-processing limits is not in this chunk.


### chunk_e23567d1f9bb_0002 lines 8671-17317

# Chunk Research: chunk_e23567d1f9bb_0002

Source: `sources/linux/kernel/bpf/verifier.c`
Line range: 8671-17317

## Scope Note

This chunk starts mid-function in the helper argument checker and ends mid-way through `reg_type_mismatch_ok()`. It covers the verifier's call handling and a large portion of instruction semantics: helper calls, BPF-to-BPF calls, callback setup/return, kfunc argument and return modeling, scalar and pointer ALU tracking, conditional jump refinement, LD_IMM/LD_ABS handling, program return-code validation, fastcall pattern detection, and scalar id cleanup.

## APIs And Entry Points

- `bpf_allow_tail_call_in_subprogs()` exposes whether tail calls can be mixed with subprograms, depending on JIT request and JIT support.
- `bpf_get_helper_proto()` fetches helper prototypes through `env->ops->get_func_proto`.
- `check_helper_call()` is the main helper-call verifier path for prototype validation, argument checking, callback dispatch, reference release/acquire handling, return register construction, map compatibility checks, helper side effects, and packet-pointer invalidation.
- `map_set_for_each_callback_args()` is an exported callback-argument initializer used by map implementations.
- `bpf_fetch_kfunc_arg_meta()` resolves allowed kfunc metadata and initializes `struct bpf_kfunc_call_arg_meta`.
- `bpf_helper_stack_access_bytes()` and `bpf_kfunc_stack_access_bytes()` summarize stack memory read/write sizes for helper/kfunc arguments, returning signed sizes to distinguish reads, writes, no access, and unknown.
- `bpf_is_kfunc_pkt_changing()` reports packet-data-changing kfuncs, currently `bpf_xdp_pull_data`.
- `check_kfunc_call()` is the main kfunc verifier path.
- `check_alu_op()`, `check_cond_jmp_op()`, `check_ld_imm()`, `check_ld_abs()`, and `check_return_code()` implement major instruction-class validation.
- `bpf_verifier_inlines_helper_call()`, `bpf_get_call_summary()`, `mark_fastcall_patterns()`, `adjust_btf_func()`, and `bpf_clear_singular_ids()` support later verifier/fixup stages.

## Helper Call Flow

The chunk first finishes helper argument validation, then defines `may_update_sockmap()` and `check_map_func_compatibility()`. Compatibility is checked from both directions: map type restricts helpers, and selected helper IDs restrict map types. It special-cases prog arrays, perf arrays, ring/user ring buffers, stack traces, cgroup maps, dev/cpu/xsk maps, map-in-map, sockmap/sockhash, storage maps, queues/stacks, bloom filters, and instruction arrays. Sockmap update/delete is allowed only in specific program/attach contexts.

Helper prototype sanity is guarded by `check_func_proto()`:

- raw memory mode is limited to one argument;
- `ARG_PTR_TO_MEM` arguments must be correctly paired with size arguments unless fixed-size metadata is present;
- memory arguments must declare read/write flags;
- BTF-id metadata must match the argument kind.

`check_helper_call()` resolves the prototype, checks GPL and helper-specific `allowed()` policy, rejects sleepable helpers in non-sleepable contexts, validates each argument through earlier chunk code, records map/key metadata for fixups, initializes raw stack-write slots, and then handles helper-specific behavior:

- releasing dynptr/reference/kptr-xchg arguments;
- enforcing no resource leaks before `tail_call` or `LD_ABS/IND`-like exits;
- pushing callback verification for `for_each_map_elem`, timers, `find_vma`, `bpf_loop`, and user ringbuf drain;
- validating `snprintf` format strings;
- disallowing unsupported dynptr sources or cgroup LSM retval edits;
- recording dynptr IDs/ref IDs for `dynptr_data`;
- marking skb/xdp dynptr writes as packet-data changes;
- tracking per-cpu allocated pointer returns.

After a helper call, caller-saved registers are invalidated, R0 is modeled based on `fn->ret_type`, nullable returns get fresh IDs, acquire helpers create reference states, dynptr/pointer-cast returns inherit metadata, return scalar ranges are refined for selected helpers, map/helper compatibility is checked, callchain buffer allocation is requested for stack helpers, and packet pointers are cleared when helper semantics can move packet data. Tail calls inside subprograms fork the fall-through path and prepare a synthetic function exit.

## Function And Callback Calls

`setup_func_entry()` allocates the next call frame, initializes callee state, invokes a supplied callee-state callback, and advances `curframe`. `btf_check_func_arg_match()` and `btf_check_subprog_call()` compare caller register states against subprogram BTF argument metadata, supporting scalar, context pointer, memory pointer, dynptr, arena, BTF-ID pointer, and untrusted pointer cases. Failed BTF matching marks subprogram BTF info unreliable except for verifier bugs.

`check_func_call()` handles direct BPF-to-BPF calls. Global subprogram calls are assumed valid after BTF checks, are forbidden while holding locks, and reject calls to sleepable globals from non-sleepable contexts. Global calls mark the subprogram for later verification, clear caller-saved regs, and model R0 as unknown scalar for non-void returns. Static calls allocate a callee frame and redirect `insn_idx` to the subprogram start.

`push_callback_call()` handles helper/kfunc callbacks. It verifies callback function BTF when possible, marks subprogram metadata (`is_cb`, `is_async_cb`), validates that the caller is a callback-calling helper/kfunc, pushes either an async callback state or a regular callback state, and installs callback-specific register state. Callback setup helpers in this chunk cover map iteration, loop callbacks, timers/workqueues/task-work, `find_vma`, user ringbuf dynptr callbacks, and rbtree insert comparison callbacks. `prepare_func_exit()` validates callback return ranges, rejects returning stack pointers, copies R0 to caller for normal calls, returns to callsite for callbacks, frees callee state, and widens imprecise scalars on callback convergence.

## Reference, Lock, RCU, And Resource State

The chunk manipulates verifier state across `env->cur_state`, `struct bpf_func_state`, register metadata, stack spill metadata, and acquired reference arrays:

- `release_reference_nomark()` removes a `REF_TYPE_PTR` acquired reference without touching registers.
- `release_reference()` also invalidates all registers sharing `ref_obj_id`.
- `invalidate_non_owning_refs()` invalidates non-owning reference registers.
- `check_reference_leak()` rejects lingering acquired refs at program/exception exit, with a struct_ops exception for returning a referenced kptr.
- `check_resource_leak()` combines reference, spin lock, IRQ, RCU, and preempt-disabled region checks.
- `ref_set_non_owning()` and `ref_convert_owning_non_owning()` convert owning allocated-object refs into non-owning refs while preserving required lock context.
- `check_reg_allocation_locked()` ensures graph-root operations are protected by a lock in the same allocation as the map value or allocated object.
- `process_irq_flag()` tracks stack-stored IRQ flags for local IRQ save/restore and resource-spin-lock irqsave variants.

Sleepability is checked through `in_sleepable_context()` and `non_sleepable_context_description()`, which consider active RCU, preempt, spin lock, and IRQ-disabled regions as well as program sleepability. Kfuncs for `bpf_rcu_read_lock/unlock` and `bpf_preempt_disable/enable` update per-state counters, and RCU unlock strips `MEM_RCU` into untrusted pointers when the last active RCU lock is released.

## Kfunc Classification And Call Flow

The chunk defines the special kfunc ID table and a large classifier layer based on BTF parameter suffixes and BTF pointer target types. Recognized suffix conventions include `__k`, `__ign`, `__map`, `__alloc`, `__uninit`, `__refcounted_kptr`, `__nullable`, `__str`, `__irq_flag`, `__sz`, and `__szk`. Recognized structural pointer arguments include dynptr, iter, list/rbtree head/node, timer, workqueue, task work, resource spin lock, program aux, map, callback, context, memory, refcounted kptr, and null.

`check_kfunc_args()` loops over BTF parameters and validates each register. It enforces scalar constants, return-buffer size annotations, nullable rules, trusted/RCU/reference requirements, release-argument tracking, exact stack/memory sizes, dynptr initialization/clone/discard semantics, iterator construction, list/rbtree graph rules under locks, map/workqueue/task-work map identity, timer fields, IRQ flag stack state, and resource spin lock operation type. It also skips ignored and implicit arguments.

`check_special_kfunc()` handles return modeling for special vmlinux kfuncs:

- `bpf_obj_new` and `bpf_percpu_obj_new` allocate typed local objects from program BTF, validate struct/scalar-only constraints, initialize allocator state, and set R0 as `PTR_TO_BTF_ID | MEM_ALLOC` with optional `MEM_PERCPU`.
- `bpf_refcount_acquire` returns an allocated object typed from the argument.
- list/rbtree node-returning APIs create graph-node register state.
- `bpf_cast_to_kern_ctx` and `bpf_rdonly_cast` model trusted/untrusted typed memory.
- dynptr slice APIs return memory pointers with dynptr IDs, readonly/write flags, packet access checks, and possible nullable returns.

`check_kfunc_call()` fetches metadata, handles failed-lock-acquire branch creation for resource spin locks, rejects unexpected `__bpf_trap`, enforces capabilities for destructive kfuncs, checks sleepability, validates arguments, pushes callbacks for rbtree add/workqueue/task-work APIs, updates RCU/preempt state, rejects RCU-protected calls outside RCU critical sections, releases references, converts inserted graph nodes to non-owning refs, handles `bpf_throw` exception exits, clears caller-saved registers, models scalar/pointer/void returns from BTF, attaches acquired reference IDs, processes iterator-next state, records `call_session_cookie`, and routes `bpf_throw` into `process_bpf_exit_full()`.

## ALU And Pointer Arithmetic

Pointer arithmetic is handled by `adjust_ptr_min_max_vals()`. It rejects 32-bit pointer arithmetic, nullable pointer arithmetic, unsupported pointer kinds, invalid offsets, pointer bitwise operations, scalar-minus-pointer, and stack-pointer subtraction. It permits selected pointer bases such as context, map value/key, stack, packet/meta, TP buffer, BTF ID, memory, buffer, function, dynptr, and limited zero arithmetic on const map/flow pointers. For packet pointers, variable arithmetic creates new IDs and clears range metadata when safety can no longer be proven.

Speculation hardening is woven into pointer and scalar ALU:

- `sanitize_val_alu()` marks scalar ALU state for masking unless bypassed.
- `sanitize_ptr_alu()` computes masking direction and bounds for pointer +/- scalar, records fixup metadata in `insn_aux_data`, and can push speculative states with unknownized ALU operands.
- `sanitize_check_bounds()` requires unprivileged pointer arithmetic results to stay in stack/map bounds.

Scalar arithmetic is modeled through paired 32-bit and 64-bit range/tnum helpers for add, sub, mul, unsigned/signed div, unsigned/signed mod, and/or/xor, left/right/arithmetic shifts, and byte swaps. `adjust_scalar_min_max_vals()` only computes precise output when the operator is safe to model, otherwise it marks the destination unknown. It handles BPF division/modulo-by-zero semantics, ALU32 zero extension, and range synchronization.

`adjust_reg_min_max_vals()` dispatches pointer-vs-scalar and scalar-vs-scalar operations, supports arena pointer arithmetic with 32-bit pointer semantics, propagates precision requirements, and maintains linked scalar IDs plus constant deltas for compiler patterns like `r1 = r2; r1 += const; if r2 < ...`.

`check_alu_op()` validates END/NEG/MOV and ordinary ALU instructions, including addr-space casts for arena programs, sign/zero extension moves, partial-copy pointer rejection, immediate scalar assignment, division-by-zero rejection, and shift-width validation.

## Conditional Branches And Range Refinement

`is_branch_taken()` predicts branches using packet-pointer facts, pointer-vs-zero nullness, and scalar range/tnum facts. `simulate_both_branches_taken()` applies refinement to both true and false copies and treats range invariant violations as dead branches. `rev_opcode()` and `flip_opcode()` support reversing branch conditions.

`regs_refine_cond_op()` refines register bounds and tnums for true/false conditional outcomes. It handles equality intersection, inequality edge tightening against constants, bit-test refinement, unsigned comparisons, and signed comparisons in both JMP and JMP32 forms.

`check_cond_jmp_op()` validates conditional jumps, including `BPF_JCOND` may-goto behavior. For predictable branches it follows only the live path and may push the other path for speculative execution. For unknown branches it collects linked scalar registers, pushes the jump target branch, copies refined false/true register states, synchronizes linked registers across branches, propagates nullness for pointer equality/inequality, marks all copies of nullable map/kptr-like pointers as null or not-null, records packet range proofs with `try_match_pkt_pointers()`, and rejects unsupported pointer comparisons.

Packet range helpers include `find_good_pkt_pointers()` and `mark_pkt_end()`. They record that packet pointers sharing an ID have a safe byte range after comparisons against packet end, or that a pointer is at/beyond packet end, enabling later branch prediction.

## Loads And Returns

`check_ld_imm()` validates `BPF_LD_IMM64` and models:

- plain 64-bit scalar immediates;
- pseudo BTF IDs as `PTR_TO_MEM` or `PTR_TO_BTF_ID`;
- pseudo function pointers as `PTR_TO_FUNC`, requiring static BTF function info;
- pseudo map values as `PTR_TO_MAP_VALUE` or arena scalars with map association;
- pseudo map FDs/indices as `CONST_PTR_TO_MAP`.

`check_ld_abs()` allows `BPF_LD_ABS/IND` only for skb-capable program types and when `env->ops->gen_ld_abs` is present. It requires R6 to be readable `PTR_TO_CTX`, rejects use with live resources because generated code may terminate, validates source registers and ctx offset, clears caller-saved registers, models R0 as a 32-bit packet scalar, and in subprograms explores the hidden exit path emitted by `bpf_gen_ld_abs()`.

`return_retval_range()` computes program-type and attach-type return ranges. It covers cgroup, tracing, raw tracepoint, kprobe session, SK lookup, LSM, netfilter, struct_ops, and extension behavior. `program_returns_void()` recognizes LSM, struct_ops, and extension void-return cases. `check_return_code()` ensures the return register is readable, non-pointer unless struct_ops returns a matching referenced kptr, scalar when a restricted range applies, precise, and within the allowed range. It can set `prog->enforce_expected_attach_type` for cgroup skb egress. `check_global_subprog_return_code()` applies simpler scalar/non-pointer checks for global subprogram exits.

## Fastcall And Metadata Maintenance

`bpf_verifier_inlines_helper_call()` reports helpers that verifier/JIT may inline under a fastcall-like contract, currently x86-64 specific. `bpf_get_call_summary()` summarizes helper or kfunc calls: number of parameters, void return, and whether fastcall applies.

`mark_fastcall_pattern_for_call()` scans spill/fill pairs around helper/kfunc calls, marks pattern instructions in `insn_aux_data`, records removable spill count for calls that actually use fastcall, and records when a subprogram must keep its fastcall stack. `mark_fastcall_patterns()` finds the lowest stack spill offset per subprogram and scans calls. `adjust_btf_func()` rewrites `func_info[].insn_off` to match discovered subprogram starts, excluding hidden subprograms.

`bpf_clear_singular_ids()` counts scalar IDs in a verifier state and clears IDs that appear only once, reducing unnecessary state coupling before later state comparison/pruning. The chunk ends inside `reg_type_mismatch_ok()`, which begins defining types that may legitimately vary at the same instruction across paths.

## Dependencies

This chunk relies heavily on verifier helpers and data structures defined outside the range:

- register/state primitives: `cur_regs`, `reg_state`, `cur_func`, `mark_reg_unknown`, `mark_reg_known_zero`, `mark_reg_invalid`, `check_reg_arg`, `check_func_arg_reg_off`, `reg_bounds_sync`, `reg_bounds_sanity_check`, `copy_register_state`, `bpf_for_each_reg_in_vstate`;
- reference and state-stack primitives: `acquire_reference`, `release_reference_state`, `push_stack`, `push_async_cb`, `find_prev_entry`, `widen_imprecise_scalars`, `free_func_state`, `init_func_state`;
- memory/argument validators: `check_func_arg`, `check_helper_mem_access`, `check_mem_access`, `check_mem_reg`, `check_mem_size_reg`, `check_kfunc_mem_size_reg`, `process_dynptr_func`, `process_iter_arg`, `process_timer_helper`, `process_timer_kfunc`, `process_spin_lock`, `process_kptr_func`, `check_map_field_pointer`;
- BTF/kfunc infrastructure: `fetch_kfunc_meta`, `btf_kfunc_is_allowed`, `btf_type_skip_modifiers`, `btf_struct_ids_match`, `btf_resolve_size`, `btf_find_struct_meta`, `btf_param_match_suffix`, special `BTF_ID_LIST` generated IDs;
- program/map/JIT hooks: `env->ops`, map ops, `bpf_jit_supports_subprog_tailcalls`, `bpf_jit_supports_exceptions`, `bpf_jit_supports_percpu_insn`, `bpf_jit_inlines_helper_call`;
- later fixup consumers of `env->insn_aux_data` fields such as map pointers, const register values, ALU sanitation metadata, fastcall patterns, kptr struct metadata, object sizes, insert offsets, and non-sleepable flags.

## Risks And Edge Cases

- Many verifier safety guarantees depend on correct metadata side effects in `insn_aux_data`; stale or conflicting map/key/ALU/fastcall metadata can affect later fixups.
- Helper and kfunc return modeling must stay synchronized with helper prototypes, BTF annotations, kfunc flags, and map field layouts. A mismatch can either reject valid programs or permit unsound pointer/reference states.
- Reference handling is fragile around nullable acquire returns, kptr exchange in RCU regions, dynptr clone/discard, graph insertion, struct_ops referenced kptr returns, `bpf_throw`, tail calls, and hidden LD_ABS exits.
- Lock and non-sleepable context counters are shared constraints across helpers, kfuncs, global calls, callbacks, RCU/preempt/IRQ APIs, and resource-spin-lock APIs. Missing a counter update can allow sleepable calls in unsafe regions or falsely report leaks.
- Packet pointer range proofs are intentionally narrow. Arithmetic or packet-changing helpers/kfuncs clear packet ranges and dynptr packet slices; failing to clear would be unsafe.
- Speculative-execution sanitation depends on consistent pointer limits across paths. The code rejects path conflicts and unsupported pointer bases because later fixup cannot safely mask them.
- Scalar range precision depends on range invariant maintenance after arithmetic and branch refinement. The code deliberately marks unknown when operators or operands are unsafe to model.
- Fastcall pattern removal is only safe if all stack accesses to fastcall spill slots are recognized pattern members; this chunk only marks candidates, while contract enforcement and removal occur later.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of `check_func_arg()`, so full helper argument semantics for all `enum bpf_arg_type` cases require the previous chunk.
- `process_bpf_exit_full()` is only forward-declared and called for `bpf_throw`; its implementation and whole exit path are outside this chunk.
- `reg_type_mismatch_ok()` is truncated at the end of the line range, so the complete policy for type mismatch at the same instruction is in the next chunk.
- Consumers of ALU sanitation metadata, fastcall markings, map/key stores, object allocation metadata, and BTF function offset adjustments are outside this range, likely in later verifier fixup/JIT-prep code.
- Several callback and subprogram invariants depend on earlier subprogram discovery, liveness, BTF preparation, and call graph analysis not included in this chunk.
- Kfunc special ID availability depends on build config macros and generated BTF ID tables; behavior for unavailable IDs needs whole-file/build-context review.


### chunk_00ba22108ef0_0003 lines 17318-20203

# Chunk Research: chunk_00ba22108ef0_0003

Source path: `sources/linux/kernel/bpf/verifier.c`
Line range: 17318-20203

## Scope

This chunk covers the verifier's late instruction-analysis path and top-level program verification orchestration. It starts inside pointer-type mismatch policy, then defines the main per-instruction verifier loop, pseudo `ldimm64` resolution for maps/BTF, verifier state cleanup, subprogram verification, attach-target validation, kfunc call fixups, and `bpf_check()`, the public verifier entry point for BPF program loading.

## APIs and Entry Points

- `save_aux_ptr_type(env, type, allow_trust_mismatch)` stores per-instruction pointer source type in `env->insn_aux_data[env->insn_idx].ptr_type` and rejects paths that reuse one instruction with incompatible pointer classes. When `allow_trust_mismatch` is true, it can merge `PTR_TO_MEM`/`PTR_TO_BTF_ID` trustedness and read-only flags to force safer probe-memory handling.
- `process_bpf_exit_full(env, do_print_state, exception_exit)` centralizes BPF exit processing, resource leak checks, nested function exit unwinding, and return-code validation. It returns local control codes `PROCESS_BPF_EXIT` or `INSN_IDX_UPDATED` for `do_check()`.
- `check_indirect_jump(env, insn)` validates `gotox *dst_reg` using a `PTR_TO_INSN` register backed by `BPF_MAP_TYPE_INSN_ARRAY`, expands possible target offsets from the map, pushes all but one target onto verifier stack, and transfers `env->insn_idx` to the final target.
- `do_check_insn(env, do_print_state)` dispatches one instruction by class to ALU, memory, jump/call/exit, atomic, `ld_abs`, and `ld_imm` handlers. It is the immediate instruction semantics layer used by the loop in `do_check()`.
- `do_check(env)` is the main abstract-interpretation loop. It enforces complexity limits, state pruning, jump history, offload validation, verifier logging, speculative nospec handling, branch-pop scheduling, and instruction index advancement.
- `check_and_resolve_insns(env)` performs early opcode/field validation and rewrites pseudo `BPF_LD | BPF_IMM | BPF_DW` instructions into concrete map or kernel-symbol addresses while filling instruction auxiliary metadata.
- `do_check_common(env, subprog)`, `do_check_main(env)`, and `do_check_subprogs(env)` allocate initial verifier state, seed argument register types, run `do_check()`, and lazily verify called global subprograms.
- `bpf_check_attach_target(log, prog, tgt_prog, btf_id, tgt_info)` validates tracing/extension/LSM attach targets, resolves BTF function prototypes and target addresses, and enforces sleepability, fentry/fexit nesting, extension compatibility, and modify-return policy.
- `check_attach_btf_id(env)` wraps attach-target validation for program type, sets verifier ops for freplace, stores attach metadata in `prog->aux`, rejects denied/noreturn targets, and creates a trampoline.
- `bpf_fixup_kfunc_call(env, insn, insn_buf, insn_idx, cnt)` converts verified kfunc calls into executable call sequences or inlined instruction sequences using kfunc descriptors and instruction auxiliary metadata.
- `bpf_check(prog, attr, uattr, uattr_size)` is the visible verifier entry point for loading a BPF program. It allocates `bpf_verifier_env`, runs all prechecks, CFG/liveness/data-flow passes, semantic verification, post-verification rewrites, log finalization, used map/BTF transfer, runtime selection, and cleanup.

## Control Flow

`do_check()` loops until the verifier stack is empty. Each iteration validates `env->insn_idx`, increments `env->insn_processed`, snapshots `state->last_insn_idx`/`state->insn_idx`, handles prune points through `bpf_is_state_visited()`, records jump history, services signals/rescheduling, logs state/instruction text, and lets offload backends verify the current instruction. It marks the instruction seen before checking precomputed constant register assumptions and speculative `nospec` state.

After `do_check_insn()` returns, `do_check()` interprets the result as: negative error, `PROCESS_BPF_EXIT`, `INSN_IDX_UPDATED`, or normal fall-through. Recoverable speculative errors set `insn_aux->nospec`, clear ALU sanitization state, and terminate that speculative path. Branch/path termination goes through the `process_bpf_exit` label, where branch counts are updated and `pop_stack()` chooses the next pending verifier state or ends verification.

The instruction dispatcher maps BPF classes to specialized validators. Calls are restricted while locks are held except allowed unlock/kptr exchange/kfunc cases, then routed to subprogram, kfunc, or helper call checking. Direct jumps update `env->insn_idx`; indirect jumps validate an instruction-array map and fan out target paths. `BPF_EXIT` defers to `process_bpf_exit_full()`.

`check_and_resolve_insns()` first computes the program tag, then walks instruction memory linearly. Double-wide load-immediate instructions require a valid zeroed second half, reserved `off == 0`, and one of the known pseudo source encodings. Pseudo BTF IDs are resolved through `check_pseudo_btf_id()`. Pseudo map FD/index forms add the map to `env->used_maps`, store `aux->map_index`, and rewrite immediates to either the map pointer or a direct value pointer. Other instructions go through opcode-table and reserved-field validation.

`bpf_check()` sequences verifier phases roughly as allocation and capability setup, fd-array ingestion, BTF/subprogram/kfunc discovery, instruction resolution, offload preparation, CFG/postorder/liveness/attach checks, constant-register and dead-branch analysis, SCC/live-register/fastcall analysis, main and global subprogram semantic checks, optional offload finalization, stack-depth and rewrite passes, context/fixup/subregister/call-arg rewrites, log finalization, successful used-map/BTF publication, pseudo immediate conversion, runtime selection, and cleanup.

## State and Data Mutations

- `env->insn_aux_data` is central. This chunk writes `ptr_type`, `btf_var`, `map_index`, `map_off`, `seen`, `zext_dst`, `orig_idx`, speculative `nospec`/`alu_state`, and kfunc fixup fields such as `kptr_struct_meta`, `obj_new_size`, `insert_off`, `arg_prog`, and `non_sleepable`.
- `env->cur_state`, verifier stack, `free_list`, `explored_states`, SCC info, and branch counters are allocated, pruned, popped, and released by `do_check_common()`, `do_check()`, and `free_states()`.
- Map and BTF lifetime state is accumulated in `env->used_maps`, `env->used_map_cnt`, `env->used_btfs`, and `env->used_btf_cnt`. Successful verification copies these arrays into `prog->aux->used_maps` and `prog->aux->used_btfs`; failure paths release refs locally.
- Program auxiliary state is updated for stack depth, struct_ops attach info, attach target metadata, saved destination program type/attach type, destination trampoline, arena map, verifier zext behavior, verified instruction count, and temporary extension-program attach type inheritance.
- Global/static state touched here includes lazy `btf_vmlinux` initialization under `bpf_verifier_lock`, denied BTF ID sets, noreturn deny set, and module references for BTF/attach targets.
- Instruction memory is mutated: pseudo map/BTF `ldimm64` immediates become kernel pointers or symbol addresses; dead code in unprivileged verification becomes `ja -1`; later fixup phases may inline or replace kfunc calls; successful programs have pseudo `ldimm64` source registers normalized by `convert_pseudo_ld_imm64()`.

## Dependencies

This chunk depends heavily on earlier verifier helpers for register and memory semantics: `check_alu_op()`, `check_load_mem()`, `check_store_reg()`, `check_atomic()`, `check_mem_access()`, `check_cond_jmp_op()`, `check_ld_abs()`, `check_ld_imm()`, helper/kfunc/subprogram call checkers, verifier state comparison/pruning, and reference/resource leak checks.

It relies on BTF and kernel symbol infrastructure: `btf_type_by_id()`, `btf_name_by_offset()`, `btf_resolve_size()`, `btf_type_skip_modifiers()`, `btf_distill_func_proto()`, `kallsyms_lookup_name()`, raw tracepoint lookup, module BTF refcounting, BTF ID sets, LSM hooks, struct_ops descriptors, and kfunc descriptors.

Map handling depends on fd lookup helpers, map refcounting, map direct-value address callbacks, cgroup storage assignment, offload device matching, arena support, instruction-array initialization/copy/release, and map-specific record metadata for locks/list/rbtree fields.

Top-level verification depends on passes defined outside this chunk: BTF info validation, subprogram/kfunc discovery, CFG checking, postorder computation, stack liveness, constant register computation, dead branch pruning, topological sorting, SCC computation, live register analysis, fastcall pattern marking/removal, loop optimization, dead-code optimization, context access conversion, misc fixups, subregister zero-extension optimization, and runtime selection.

## Risks and Invariants

- Pointer type reuse is security-sensitive. `save_aux_ptr_type()` rejects intersecting paths using incompatible pointer classes at one instruction; loosening `reg_type_mismatch_ok()` or trust merging could allow one branch's proof to be reused for unsafe memory access in another branch.
- `check_indirect_jump()` assumes `PTR_TO_INSN` registers are correctly tied to initialized `BPF_MAP_TYPE_INSN_ARRAY` maps. Index range overflow and `map->max_entries` checks prevent out-of-table jumps; failure to maintain unique target collection or marking would affect path coverage.
- The `do_check()` loop must keep `prev_insn_idx`, `env->insn_idx`, branch counts, and verifier stack synchronized. Incorrect handling of `PROCESS_BPF_EXIT`, `INSN_IDX_UPDATED`, speculative `nospec`, or `pop_stack()` can either skip reachable code or loop verification indefinitely.
- Pseudo instruction resolution rewrites user-provided FDs/BTF IDs into kernel addresses before deeper verification. It must validate double-wide instruction shape, reserved fields, fd-array bounds, BTF object ownership, and direct map value offsets to avoid stale pointers or confused metadata.
- Refcount transfer is split between verifier-local arrays and program auxiliary arrays. Error paths depend on whether `prog->aux->used_maps`/`used_btfs` have been set; partial allocation failures after map/BTF copying are a subtle leak/double-free boundary.
- Attach validation has many compatibility gates: extension programs cannot replace unreliable/static or non-JITed targets, cannot create extension recursion, and cannot extend fentry/fexit/fsession. Sleepable and modify-return permissions depend on config, BTF/kfunc flags, LSM hooks, syscall naming, error-injection lists, and module symbol resolution.
- `bpf_check()` frees `env->explored_states` at `skip_full_check` before later cleanup uses `free_states()` only inside `do_check_common()`. Passes before semantic verification must not leave live state requiring `free_states()` cleanup.
- Privileged and unprivileged post-verification rewrites differ: privileged programs may hard-wire/remove dead code and NOPs, while unprivileged programs sanitize unseen code into a trapping jump. This is a security boundary around dead-at-runtime code.

## Unresolved Cross-Chunk References

- The start of `reg_type_mismatch_ok()` is outside this chunk, so the complete set of pointer classes allowed to vary across paths is only partially visible.
- `process_bpf_throw` or other exceptional-exit callers are not visible; `process_bpf_exit_full(..., exception_exit=true)` behavior is present but its call sites are outside this range.
- Core verifier semantics for ALU, memory, helper calls, kfunc calls, subprogram calls, branch checks, resource leaks, and state pruning are referenced but defined in earlier chunks.
- CFG, liveness, SCC, constant-register, dead-branch, fastcall, loop optimization, context conversion, and misc fixup implementations are external to this chunk, even though `bpf_check()` orders them.
- Kfunc descriptor population and special kfunc ID lists are outside this range; this chunk only specializes and rewrites calls after prior validation has stored descriptor and aux metadata.
- Attach-related helpers for LSM, struct_ops, trampolines, BTF type matching, module symbol lookup, and architecture/config-specific policies are referenced but not fully defined here.
- Final cleanup and release behavior for program auxiliary map/BTF arrays after runtime selection is outside this chunk; this chunk only covers verifier-side handoff and immediate failure cleanup.

