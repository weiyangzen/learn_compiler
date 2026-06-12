# Research: sources/linux/kernel/bpf/core.c

## Purpose

`core.c` is the central BPF runtime implementation. It allocates and frees `struct bpf_prog`, patches instructions, manages JIT memory and kallsyms integration, provides the interpreter when JIT is not mandatory, selects runtime execution mode, maintains program arrays, releases program dependencies, defines core helper stubs, and exposes BPF tracing/line-info utilities.

## Important APIs/Data Structures

- Program allocation/lifetime: `bpf_prog_alloc_no_stats()`, `bpf_prog_alloc()`, `bpf_prog_realloc()`, `__bpf_prog_free()`, `bpf_prog_free()`.
- Instruction mutation: `bpf_patch_insn_single()`, `bpf_remove_insns()`, branch adjustment helpers, and line-info adjustment.
- JIT support: `bpf_jit_binary_alloc/free()`, pack allocator `bpf_prog_pack_alloc/free()`, `bpf_jit_binary_pack_alloc/finalize/free()`, `bpf_jit_charge_modmem()`, `bpf_jit_blind_constants()`, and weak arch hooks.
- Symbolization: `bpf_ksym_add/del()`, `bpf_prog_kallsyms_add/del()`, `bpf_address_lookup()`, `is_bpf_text_address()`, `bpf_prog_ksym_find()`, `search_bpf_extables()`.
- Interpreter: `___bpf_prog_run()`, stack-size-specialized interpreter wrappers, `bpf_patch_call_args()`, and opcode table validation through `bpf_opcode_in_insntable()`.
- Runtime selection: `__bpf_prog_select_runtime()` and `bpf_prog_select_runtime()`.
- Program arrays: `bpf_prog_array_alloc/free/free_sleepable/length/is_empty/copy/update_at/delete_safe_at/copy_info()`.
- Cleanup helpers: `__bpf_free_used_maps()`, `__bpf_free_used_btfs()`, `bpf_prog_free_deferred()`.

## Control Flow

Program allocation creates a vmalloc-backed `struct bpf_prog`, an auxiliary struct, active-state percpu storage, optional stats, mutexes, stream state, and initial JIT/blinding flags. Patching a single instruction can expand the program, so it first probes branch-offset overflow, reallocates, shifts instructions, writes the patchlet, adjusts branch offsets and line info, then returns the possibly moved program.

JIT memory is either page allocated with randomized image offset or carved from ROX program packs. Pack allocation reserves chunks in large executable regions, uses arch text copy/invalidate hooks for ROX mutation, and charges against the BPF JIT memory limit. Constant blinding clones the program and rewrites immediates into randomized instruction sequences before JIT compilation.

When JIT is unavailable or not required, runtime selection chooses a stack-size-specialized interpreter. `___bpf_prog_run()` is a computed-goto interpreter for public and internal opcodes, including arithmetic, loads/stores, atomics, helper calls, tail calls, jumps, speculation barriers, and probe-memory loads. If JIT is requested, `bpf_prog_jit_compile()` may blind constants, call the arch JIT, restore aux data on failure, and finalize jited line info. Runtime selection then locks the program read-only and validates tail-call map compatibility.

Program arrays are NULL-terminated arrays of `bpf_prog_array_item`. Updates and deletes can substitute a dummy always-allow program to keep arrays safe while concurrent readers traverse under RCU. Final program free is deferred to a work item that drops maps, BTFs, tokens, trampolines, dev-bound state, subprogram JIT images, and cgroup attach-type references.

## Dependencies

This file depends broadly on BPF core headers, verifier state, BTF, skbuff support, vmalloc/execmem, RCU, kallsyms, latch trees, perf events, memory control, crypto SHA-256, architecture JIT hooks, and optional BPF syscall support. Many arch- or config-specific features are provided through weak symbols so the core can build across configurations.

## Integration Points

Verifier code calls instruction patching, runtime selection, JIT line-info allocation, and tail-call compatibility checks. JIT backends call binary allocation/free helpers, kallsyms helpers, function-address resolution, and weak hook overrides. Cgroup, tracing, perf, XDP, and other BPF hook code use program arrays and runtime helpers. `check_btf.c` supplies line info later consumed by `bpf_find_linfo()` and JITed line lookup.

## Risks

Instruction patching must keep branch offsets, subprogram calls, and line info consistent after reallocation. JIT pack memory has strict ROX, text-copy, invalidation, and accounting requirements; mismatched header sizes or failed arch hooks can leak or corrupt executable memory. Constant blinding must avoid pseudo-function immediates and maintain aux ownership across clone/original swaps. Program arrays intentionally use dummy entries under RCU, so length/copy/update logic must consistently skip them. Interpreter behavior must remain aligned with verifier opcode validation and JIT semantics.

## Test/Build Signals

Build coverage should include `CONFIG_BPF_JIT`, `CONFIG_BPF_JIT_ALWAYS_ON`, `CONFIG_BPF_SYSCALL`, `CONFIG_FINEIBT`, `CONFIG_PERF_EVENTS`, NET-less weak stubs, and multiple architectures. Runtime tests should cover interpreter execution for all opcode classes, tail calls and tail-call limits, program patch expansion/removal, constant blinding, JIT fallback and mandatory-JIT failure, program-array copy/update/delete behavior under RCU, kallsyms lookup, JIT memory accounting/pack allocation/free, deferred program free, line-info lookup, and timed `may_goto` violation reporting.
