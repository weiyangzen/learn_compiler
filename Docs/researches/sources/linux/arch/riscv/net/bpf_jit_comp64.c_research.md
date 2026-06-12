# Research: sources/linux/arch/riscv/net/bpf_jit_comp64.c

## Purpose
This file is the RV64 BPF JIT backend. It emits native 64-bit RISC-V code for eBPF programs and also contains the architecture-specific support for exception-table fixups, text poking, trampolines, fentry/fexit/modify-return hooks, arena support, and capability reporting for newer BPF features.

## Important APIs/Data Structures
Key state includes `regmap`, `pt_regmap`, and the flag bits recorded in `ctx->flags` for saved-register and tail-call usage. Major helpers include `emit_addr()`, `emit_imm()`, `emit_branch()`, `emit_call()`, atomic emitters, `add_exception_handler()`, `bpf_arch_text_poke()`, and the trampoline builders `__arch_prepare_bpf_trampoline()`, `arch_prepare_bpf_trampoline()`, and `arch_bpf_trampoline_size()`. Public JIT hooks are `bpf_jit_emit_insn()`, `bpf_jit_build_prologue()`, `bpf_jit_build_epilogue()`, and the support predicates such as `bpf_jit_supports_kfunc_call()`, `bpf_jit_supports_arena()`, and `bpf_jit_supports_insn()`.

## Control Flow
The normal JIT path uses `bpf_jit_emit_insn()` to translate each BPF opcode into RV64 instructions, relying on native 64-bit arithmetic where available and adding zero/sign extension for 32-bit BPF semantics when needed. The function handles special cases for user pointer casts, percpu addresses, helper calls, tail calls, memory accesses, atomic operations, and exception-table generation for probe-memory style accesses. `bpf_jit_build_prologue()` emits the optional KCFI preamble, reserved fentry patch slots, tail-call-counter initialization, a compact save set based on actually used callee-saved registers, and optional arena setup. Separate trampoline logic computes stack layout for traced-function arguments, cookies, metadata, return values, and BPF run context, then emits entry, optional original-call invocation, fentry/fmod_ret/fexit programs, and epilogue return sequences. Text-poke support compares expected instructions in place and patches fentry/call sites under `text_mutex`.

## Dependencies
The file depends on the shared JIT encoder layer, generic BPF and trampoline infrastructure, text-patching support, CFI helpers, RISC-V percpu and thread-info layout, exception-table conventions, and optional ISA extensions such as ZACAS for certain atomics. It also relies on verifier metadata, arena metadata, and BTF function-model information for trampoline generation.

## Integration Points
This is the main RV64 implementation behind the architecture’s BPF JIT, trampolines, and dynamic BPF patching support. It integrates with kernel text patching, extable handling, ftrace-style entry hooks, BPF trampoline execution, helper-call dispatch, kfunc support, session cookies, percpu helpers, and arena-backed programs.

## Risks
This file has one of the widest architecture-specific BPF blast radii in the tree. Risks include incorrect prologue sizing causing convergence failures, bad branch-range fallback generation, mismatched trampoline stack layout, wrong text-poke validation, extable fixup corruption, and subtle ISA-feature assumptions around atomics or compressed instruction use. Because the file mixes normal JIT, patching, and trampoline code, regressions can affect unrelated BPF features.

## Test/Build Signals
Observable signals include JIT convergence in the core driver, support predicates exposed to generic BPF code, successful text pokes, and trampoline construction without size mismatches. Runtime diagnostics include range errors, unsupported instruction reports, and patching failures. In practice this file is validated by broad BPF JIT, tracing, trampoline, and kfunc selftests on RV64 hardware.
