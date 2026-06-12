# Research: sources/linux/arch/powerpc/net/bpf_jit_comp.c

## Purpose
- Implements the shared PowerPC eBPF JIT front-end: multi-pass compilation orchestration, final text allocation/finalization, exception-table population, trampoline generation, and live text patching.
- Provides architecture-level capability queries and lifecycle helpers that generic BPF infrastructure calls regardless of 32-bit or 64-bit backend details.

## Important APIs/Data Structures
- `bpf_int_jit_compile()` is the main compiler entry point. It runs sizing passes, allocates packed executable memory, invokes the width-specific prologue/body/epilogue builders, and finalizes the resulting image.
- `bpf_add_extable_entry()`, `bpf_arch_text_copy()`, `bpf_arch_text_invalidate()`, `bpf_jit_free()`, and the `bpf_jit_supports_*()` functions expose the architecture services the generic BPF core expects.
- Trampoline support centers on `__arch_prepare_bpf_trampoline()`, `arch_prepare_bpf_trampoline()`, `arch_bpf_trampoline_size()`, and `bpf_arch_text_poke()`.

## Control Flow
- Compilation starts with a dry sizing pass through the backend body generator, optionally repeats to stabilize tail-call or branch-range-sensitive code size, reallocates register assignments, computes final length, then performs two real emission passes into RW memory before finalizing into RO executable text.
- If probe-memory loads are present, the last pass populates exception-table entries and per-insn fixups adjacent to the emitted program image.
- Trampoline generation builds a synthetic stack frame, optional session-cookie and return-value slots, invokes fentry/fmod_ret/fexit programs around the traced function, and emits different patching/synchronization paths for BPF program entry versus generic call-site modification.

## Dependencies
- Depends on the shared macros and context from `bpf_jit.h`, width-specific body builders, module/text patching infrastructure, packed BPF image allocators, and generic BPF trampoline helpers.
- Uses PowerPC-specific instruction patching, cache/TLB-safe text mutation, and ABI details such as ELFv1 function descriptors and TOC handling.

## Integration Points
- This file is the bridge between generic verifier/BPF core state and the PowerPC instruction emitter chosen by `net/Makefile`.
- Its text-poke logic must cooperate with ftrace/out-of-line trampolines, BPF subprograms, private stacks, and exception-table handling in the wider kernel.

## Risks
- The multi-pass compiler relies on stable dummy-pass accounting from the backend; any drift can cause wrong branch targets, bad extable offsets, or final-length mismatches.
- Text patching and trampoline attachment are concurrency-sensitive. The code carefully stages long-branch stub updates and issues global `isync`; mistakes here become live-patching bugs rather than compile-time failures.
- One capability helper is suspicious: `bpf_jit_supports_fsession()` returns `-EOPNOTSUPP` from a `bool` function on PPC32, which coerces to `true` in C and could misrepresent support.

## Test/Build Signals
- The compiler emits optional verbose dumps when `bpf_jit_enable > 1`, which is the clearest runtime signal for codegen size and pass stability.
- Support-query functions advertise what generic BPF features PowerPC can use on 64-bit versus 32-bit builds.
- No dedicated self-tests live here; practical validation comes from successful JIT compilation, trampoline attach/detach, probe-memory exception handling, and safe text patching under load.
