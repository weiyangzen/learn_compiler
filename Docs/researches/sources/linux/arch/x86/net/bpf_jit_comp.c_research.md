# Research: sources/linux/arch/x86/net/bpf_jit_comp.c

## Purpose
This file is the x86-64 eBPF JIT backend. It translates verified BPF bytecode into native x86-64 instructions, manages prologue and epilogue generation, emits helpers for loads, stores, atomics, calls, tail calls, trampolines, dispatchers, exception support, private stacks, and text patching, and finalizes executable images for runtime use.

## Important APIs/Data Structures
- `emit_code()` and the `EMIT*` macros are the primitive byte emitters used by the whole backend.
- Register mapping is encoded in `reg2hex[]` and `reg2pt_regs[]`, with helpers like `is_ereg()`, `add_1mod()`, and `add_2reg()` handling x86 encoding details.
- `struct jit_context` carries per-compilation state such as cleanup targets and offsets needed across passes.
- `do_jit()` is the main instruction-selection and machine-code emission routine for one pass over the BPF program.
- `bpf_int_jit_compile()` drives multi-pass sizing, allocation, final emission, binary finalization, and cleanup.
- Trampoline and dispatcher support is implemented by `__arch_prepare_bpf_trampoline()`, `arch_prepare_bpf_trampoline()`, `emit_bpf_dispatcher()`, and `arch_prepare_bpf_dispatcher()`.
- Runtime patching support lives in `bpf_arch_text_invalidate()`, `__bpf_arch_text_poke()`, `bpf_arch_text_poke()`, and `bpf_arch_text_copy()`.
- Feature probes such as `bpf_jit_supports_kfunc_call()`, `bpf_jit_supports_exceptions()`, `bpf_jit_supports_private_stack()`, and `bpf_jit_supports_timed_may_goto()` advertise backend capabilities to the rest of the BPF subsystem.

## Control Flow
`bpf_int_jit_compile()` exits early if JITing was not requested, allocates or reuses `jit_data`, optionally allocates a percpu private stack, seeds rough instruction addresses, and then iterates through up to `MAX_PASSES` until code size converges. Each pass calls `do_jit()`.

`do_jit()` computes stack and arena context, detects callee-saved register usage, emits the function prologue, saves registers, and then walks every BPF instruction. The large `switch` dispatches on BPF opcodes and emits matching x86-64 sequences for ALU operations, moves, memory access, atomics, helper calls, kfunc calls, branches, exception-aware loads, tail calls, and exits. It records instruction offsets in `addrs[]`, optionally copies emitted bytes into the writable image, and emits epilogue and exception-table state at the end.

After convergence, `bpf_int_jit_compile()` allocates executable storage plus extable space, reruns emission into the final image, optionally dumps code, finalizes the text image, performs tail-call fixups, updates instruction pointers and line-info metadata, and publishes `prog->bpf_func` and `prog->jited_len`. `bpf_jit_free()` later finalizes any deferred image, frees executable memory, validates private-stack guards, and releases auxiliary state.

## Dependencies
- BPF core types and helpers from Linux headers such as `linux/filter.h`, `linux/bpf.h`, and verifier-provided metadata on `struct bpf_prog` and `aux`.
- x86 text-management and control-flow infrastructure from `asm/text-patching.h`, `asm/extable.h`, `asm/ftrace.h`, `asm/unwind.h`, `asm/cfi.h`, and `asm/nospec-branch.h`.
- Kernel executable-memory helpers such as `bpf_jit_binary_pack_alloc()`, `bpf_jit_binary_pack_finalize()`, and `set_memory` support via included arch headers.
- The separate assembly helper `arch_bpf_timed_may_goto` is referenced indirectly via the backend capability and call emission logic for timed may-goto support.

## Integration Points
- Produces executable bodies for regular BPF programs through `bpf_int_jit_compile()`.
- Supports tail-call patching and runtime updates through the text-poke entry points.
- Exposes x86-64 trampoline generation for fentry/fexit/mod_ret style BPF attachment.
- Supplies dispatcher generation for multi-program dispatch sites.
- Integrates with exception handling through `ex_handler_bpf()` and extable generation.
- Integrates with ORC unwinding and private-stack walking through `arch_bpf_stack_walk()`.

## Risks
- The backend is encoding-sensitive: small mistakes in register-extension bits, displacement sizing, or conditional-jump shrink/expand rules can miscompile programs or break convergence.
- Multi-pass sizing depends on stable jump-length heuristics such as `is_imm8_jmp_offset()`. Regressions here can create non-converging output or mismatched final lengths.
- Tail-call, exception, and trampoline paths all manipulate raw executable text and must stay synchronized with verifier expectations and x86 control-flow hardening features like IBT/CFI.
- Private-stack and arena support introduce alternate frame layouts; any mismatch between emitted code and metadata can produce corrupt unwinds or memory corruption.

## Test/Build Signals
- Build inclusion is implied by the x86 BPF JIT path; this file contains the full `bpf_int_jit_compile()` implementation for 64-bit x86.
- Successful compilation requires x86 text patching, exception-table, and unwinder interfaces from the included arch headers.
- Runtime health signals include successful pass convergence, absence of `pr_err("bpf_jit: proglen...")`, valid binary finalization, and guard checks in `bpf_jit_free()`.
- Capability helpers provide a compact signal of supported features: kfunc calls, exceptions, private stacks, subprog tail calls, percpu instructions, arena support, pointer exchange, timed may-goto, and fsession support.
