# Research: sources/linux/arch/loongarch/net/bpf_jit.c

## Purpose
This file implements the LoongArch eBPF JIT compiler, BPF text patching, exception fixups for faulting generated code, and BPF trampoline generation for fentry/fexit/modify-return and direct trampoline paths.

## Important APIs/data structures
- JIT context types: `struct jit_ctx` and `struct jit_data`.
- Core compilation path: `bpf_int_jit_compile()`, `build_prologue()`, `build_body()`, `build_epilogue()`, `build_insn()`.
- Support helpers: `move_imm()`, `move_addr()`, `emit_call()`, `emit_atomic_rmw()`, `emit_atomic_ld_st()`, `emit_bpf_tail_call()`.
- Exception support: `ex_handler_bpf()` and `add_exception_handler()`.
- Text patching: `bpf_arch_text_copy()`, `bpf_arch_text_poke()`, `bpf_arch_text_invalidate()`.
- Trampolines: `arch_prepare_bpf_trampoline()`, `arch_bpf_trampoline_size()`, `arch_alloc_bpf_trampoline()`, `arch_free_bpf_trampoline()`.
- Capability probes: `bpf_jit_supports_kfunc_call()`, `bpf_jit_supports_arena()`, `bpf_jit_supports_fsession()`, `bpf_jit_supports_subprog_tailcalls()`.

## Control flow
- The file starts by defining the eBPF-to-LoongArch register map and prologue/epilogue stack layout, including tail-call-count handling and optional arena base storage.
- `build_insn()` translates each BPF instruction class into LoongArch instructions, handling ALU ops, branches, loads/stores, atomics, helper calls, tail calls, casts, and signed/unsigned width semantics. During dry runs it only advances `ctx->idx` and records per-insn offsets.
- `build_body()` iterates through the BPF instruction stream and records offsets for later branch resolution.
- `bpf_int_jit_compile()` performs a fake sizing pass, allocates packed RW/RX buffers plus extable space, emits final code, validates instruction slots and exception-entry counts, finalizes ROX text, flushes icache, and stores the resulting function pointer in `prog->bpf_func`.
- For subprograms it preserves intermediate `jit_data` for an extra pass and finalization after multi-function JIT assembly.
- `ex_handler_bpf()` is the architecture-specific extable handler used when generated BPF accesses fault; the code generation path records exception metadata with `add_exception_handler()`.
- Text poke helpers validate that the target site contains the expected long-jump sequence, synthesize either NOPs or a long `jirl` sequence, and patch executable text under `text_mutex`.
- Trampoline generation computes a custom frame layout, stores original args, emits calls into `bpf_trampoline_enter/exit`, optional original-function calls, cookie handling, session metadata, and return-value save/restore logic for both traced-function and direct struct-ops styles.

## Dependencies
- Generic BPF verifier/JIT infrastructure from `linux/bpf.h` and `linux/filter.h`.
- LoongArch instruction encoders and cache/text-patching helpers from `asm/inst.h` and `asm/cacheflush.h`.
- Exception-table integration with `EX_TYPE_BPF`.
- BPF program-pack allocation, trampoline helpers, arena support, and session-cookie helpers from generic BPF core.

## Integration points
- This is the architecture backend used whenever LoongArch enables eBPF JIT compilation.
- It interoperates with `mm/extable.c` for fault recovery and with kernel text patching for trampolines and entry-site modification.
- The generated code must follow LoongArch calling conventions and kernel live-text update rules.

## Risks
- The file is large and duplicates ABI, instruction-encoding, exception, and trampoline policies in one place; subtle register or offset mistakes will produce invalid executable code rather than compile-time errors.
- Multi-pass compilation depends on stable instruction counts between dry and final passes; mismatch is explicitly treated as a bug.
- Text patching validates expected old instruction bytes but still modifies live executable code, so races or stale assumptions are high impact.
- Trampoline frame layout is dense and flag-dependent, making maintenance risky when generic BPF trampoline semantics evolve.

## Test/build signals
- Build signals: `CONFIG_BPF_JIT` inclusion, successful linkage of extable handler support, and architecture trampoline hooks.
- Runtime signals: successful JITed BPF execution, working helper calls and tail calls, valid exception-table recovery, text poke success, and correct fentry/fexit/modify-return trampoline behavior.
- Diagnostic signals: `bpf_jit_dump()` when `bpf_jit_enable > 1`, `pr_info_once()` for overlong branches, and `WARN_ON` checks for exception-entry count mismatches.
