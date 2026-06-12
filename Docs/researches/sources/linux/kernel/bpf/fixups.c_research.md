# Research: sources/linux/kernel/bpf/fixups.c

## Purpose

This file performs post-verification BPF instruction rewriting and JIT preparation. It patches instructions, removes dead code and NOPs, converts context accesses, prepares subprogram JIT compilation, rewrites helper/kfunc calls, inserts speculation and exception-safe access sequences, inlines selected helpers, optimizes `bpf_loop`, and removes fastcall spill/fill patterns.

## Important APIs/data structures

- `bpf_patch_insn_data()` is the central instruction expansion helper; it updates the program, verifier aux data, subprogram starts, instruction arrays, and poke descriptors.
- `verifier_remove_insns()` removes instruction ranges and repairs subprogram starts, line info, offload state, instruction arrays, and aux data.
- Optimization entry points include `bpf_opt_hard_wire_dead_code_branches()`, `bpf_opt_remove_dead_code()`, `bpf_opt_remove_nops()`, `bpf_opt_subreg_zext_lo32_rnd_hi32()`, `bpf_optimize_bpf_loop()`, and `bpf_remove_fastcall_spills_fills()`.
- Conversion/JIT entry points include `bpf_convert_ctx_accesses()`, `bpf_jit_subprogs()`, `bpf_fixup_call_args()`, and `bpf_do_misc_fixups()`.
- Kfunc support uses `bpf_jit_find_kfunc_model()`, kfunc descriptor sorting by patched immediate/offset, and `bpf_fixup_kfunc_call()` via the miscellaneous fixup pass.

## Control flow

Instruction patching expands one instruction into a replacement range, reallocates aux data when needed, calls the low-level program patcher, then keeps verifier metadata aligned. Removal clears dynamic aux fields, removes instructions, adjusts subprogram boundaries and BTF line info, updates instruction-array maps, and compacts aux data.

Dead-code optimization first turns conditional branches with only one reachable side into unconditional jumps, then removes unseen instruction runs. NOP removal deletes `ja +0` and `may_goto +0`, backing up to catch sequences created by removal. Subregister fixup scans definitions and inserts explicit zero-extension instructions when the JIT or CMPXCHG semantics require it, or test-mode random high-32-bit poisoning when `BPF_F_TEST_RND_HI32` is set.

`bpf_convert_ctx_accesses()` inserts optional prologue/epilogue code, rewrites program-type context loads/stores through the verifier ops converter, handles narrower context loads by widening and masking, converts untrusted pointer loads to probe-memory modes, converts arena memory to 32-bit probe modes, inserts nospec barriers, and appends epilogues on main-program exits.

Subprogram JIT preparation rewrites pseudo calls/functions to temporary subprogram IDs, allocates one `bpf_prog` per subprogram, copies instruction ranges and aux metadata, JIT-compiles each, patches inter-subprogram calls to final addresses, reruns final JIT passes, registers subprogram kallsyms, then updates the main program to reference the generated function images. On JIT failure it unregisters poke descriptors, frees generated programs, and restores interpreter-compatible call fields where possible.

`bpf_do_misc_fixups()` is the broad post-verification rewrite pass. It can add a hidden exception callback, normalize arena address-space moves, rewrite signed and unsigned div/mod to avoid traps, guard probe-memory loads against user addresses, expand LD_ABS/LD_IND through program ops, sanitize pointer arithmetic for speculation, expand `may_goto` loop counters, rewrite tail calls and add poke descriptors, patch map helper calls to direct map ops or generated lookup sequences, inline selected helpers such as jiffies, CPU ID, current task, tracing argument helpers, branch snapshot, and kptr exchange, and finally publish tail-call poke tracking and sort kfunc descriptors.

`bpf_optimize_bpf_loop()` replaces verifier-approved `bpf_loop` helper calls with an inline loop that spills R6-R8, calls the callback subprogram directly, and adjusts stack depth. `bpf_remove_fastcall_spills_fills()` converts redundant fastcall spill/fill pairs to NOPs and can reduce subprogram stack depth.

## Dependencies

The file depends on BPF verifier internals, BTF/kfunc metadata, BPF JIT APIs, program offload hooks, map ops, instruction-array maps, poke descriptor tracking, perf branch snapshot static calls, XDP and socket context converters, architecture helpers for JIT support and address limits, RCU-safe program metadata, and the disassembler helper-name lookup from `disasm.h`.

## Integration points

Verifier passes call these functions after safety analysis and before execution or JIT finalization. Program-type verifier ops provide prologue, epilogue, context conversion, helper prototypes, and LD_ABS expansion. Map implementations integrate through `map_gen_lookup`, direct map op patching, and tail-call poke tracking. Architecture JITs integrate through zero-extension requirements, supported instruction probes, kfunc call range handling, and timed `may_goto` support.

## Risks

Nearly every rewrite changes instruction indexes, so stale aux data, subprogram starts, line info, poke descriptors, or instruction-array offsets can create verifier/JIT corruption. Patches must fit `INSN_BUF_SIZE` and jump offsets must remain in range. Helper inlining is architecture and configuration dependent. Security-sensitive rewrites include nospec barriers, pointer arithmetic sanitation, probe-memory guarding, tail-call bounds masking, and user-address rejection; regressions can become safety bugs. JIT fallback must preserve interpreter semantics and reject unsupported kfunc/callback/tail-call combinations.

## Test/build signals

Build coverage should include JIT and non-JIT configurations, `CONFIG_BPF_JIT_ALWAYS_ON` on/off where applicable, perf events on/off, x86 helper inlining, and architectures with different zero-extension and kfunc call capabilities. Runtime tests should cover dead code/NOP removal, subregister zext and randomized hi32 testing, context access conversion for each program type, probe-memory and arena accesses, div/mod edge cases, tail-call rewrite and poke tracking, map helper direct-call patching, kfunc descriptor sorting, bpf-to-bpf JIT success/fallback, `may_goto` stack initialization, `bpf_loop` inlining, fastcall cleanup, and line-info preservation after rewrites.
