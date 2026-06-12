# Research: sources/linux/arch/mips/net/bpf_jit_comp.c

## Purpose
Implements the common control plane and shared instruction-emission helpers for the MIPS eBPF JIT. It handles register save/restore accounting, shared ALU/JMP lowering, branch-range conversion, atomic sequences, and top-level JIT compilation passes.

## Important APIs/data structures
- Stack/register helpers: `push_regs()`, `pop_regs()`, `access_reg()`, and `clobber_reg()`.
- Shared emitters: `emit_mov_i()`, `emit_mov_r()`, `emit_alu_i()`, `emit_alu_r()`, `emit_atomic_r()`, `emit_cmpxchg_r()`, `emit_bswap_r()`, `emit_jmp_i()`, `emit_jmp_r()`, `emit_ja()`, and `emit_exit()`.
- Canonicalization/validation helpers: `valid_alu_i()`, `rewrite_alu_i()`, `valid_jmp_i()`, `setup_jmp_i()`, `setup_jmp_r()`, and `finish_jmp()`.
- Top-level compiler: `bpf_int_jit_compile()`, using `struct jit_context` and `descriptors[]` as the offset/branch-conversion table.

## Control flow
Compilation begins only if `prog->jit_requested` is set. The JIT allocates descriptor storage, runs a discovery pass over the BPF body, emits a prologue, then repeatedly recomputes offsets until branch conversions converge or the hard iteration limit is reached. After sizing, it allocates executable memory, emits final code, fills JIT line info, flips the region read-only/executable, flushes icache, and marks the program JITed.

## Dependencies
Depends on core BPF types, `asm/uasm.h` for instruction emission, cache flushing, CPU feature checks, and backend-specific `build_prologue()`, `build_epilogue()`, and `build_insn()` implementations from the 32-bit or 64-bit companion file.

## Integration points
This file is the shared core used whenever `CONFIG_BPF_JIT` is enabled on MIPS. It sits between the generic BPF verifier/program representation and the width-specific native instruction builders.

## Risks
Branch-conversion convergence, LL/SC errata workarounds, and zero-extension semantics are all correctness-sensitive. A small bug can generate executable but semantically wrong JIT code, which is harder to debug than interpreter failures.

## Test/build signals
Signals include `bpf_jit_enable` dumping support, executable-memory allocation via `bpf_jit_binary_alloc()`, and config-conditional errata workarounds such as `CONFIG_WAR_R10000_LLSC` and `CONFIG_CPU_JUMP_WORKAROUNDS`. Practical coverage comes from BPF selftests running on MIPS.
