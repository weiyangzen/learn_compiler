# Research: sources/linux/arch/parisc/net/bpf_jit.h

## Purpose
This header is the shared contract for the PA-RISC eBPF JIT backends. It centralizes register numbering, JIT context state, instruction-size constants, branch semantics, and a large macro layer for constructing HPPA instruction words used by both the 32-bit and 64-bit compilers.

## Important APIs / Data Structures
`struct hppa_jit_context` carries the BPF program pointer, generated instruction buffer, current instruction count, register-usage tracking, body/prologue/epilogue lengths, and the BPF-to-native offset table. The `HPPA_REG_*` enum defines architectural and JIT-specific scratch registers, including tail-call counter handling. The `REG_*` macros record register liveness, while the `hppa_*` and `hppa64_*` macros encode loads, stores, arithmetic, shifts, branches, and control-register operations.

## Control Flow
This file does not execute logic directly; it shapes all later code generation. Backend emitters call the instruction macros, update `ctx->ninsns`, and consult register-seen helpers to shrink save/restore sequences. Branch helpers embed the PA-RISC delay-slot and displacement conventions that later code must honor.

## Dependencies
It depends on `linux/bpf.h`, `linux/filter.h`, and `asm/cacheflush.h`, so it sits between generic BPF JIT infrastructure and PA-RISC-specific instruction encoding.

## Integration Points
`bpf_jit_comp32.c`, `bpf_jit_comp64.c`, and `bpf_jit_core.c` all include it. Its context layout and macros are the stable interface the per-ABI compilers use to build prologues, emit translated instructions, and flush generated code.

## Risks
The file encodes ABI-sensitive details such as register roles, branch displacement assumptions, and 32-bit versus 64-bit temporary register selection. Any mismatch here propagates into both JIT backends and can silently corrupt generated control flow or save/restore logic.

## Test / Build Signals
Build presence is implied by successful compilation of the PA-RISC BPF JIT sources that include this header. Runtime relevance appears when `ARCH_WANT_DEFAULT_BPF_JIT` and the PA-RISC JIT implementation are enabled and eBPF programs are JIT-compiled.
