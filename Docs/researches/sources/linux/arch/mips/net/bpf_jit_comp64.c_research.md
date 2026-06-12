# Research: sources/linux/arch/mips/net/bpf_jit_comp64.c

## Purpose
Implements the eBPF JIT backend for 64-bit MIPS CPUs. It emits native 64-bit instructions for eBPF arithmetic, memory access, helper calls, tail calls, atomics, byte-order conversions, and control flow while following the n64 ABI.

## Important APIs/Data Structures
`bpf2mips64` is the core register map from eBPF registers to native MIPS64 registers. `build_prologue`, `build_epilogue`, and `build_insn` are the public entry points consumed by the shared JIT layer. `struct jit_context` tracks clobbered/accessed registers and stack usage. Internal helpers include `emit_mov_i64`, `emit_alu_i64`, `emit_alu_r64`, `emit_bswap_r64`, `emit_ldx`, `emit_stx`, `emit_atomic_r64`, `emit_cmpxchg_r64`, `emit_call`, and `emit_tail_call`.

## Control Flow
`build_insn` dispatches on each BPF opcode and chooses 32-bit or 64-bit lowering paths. For ALU32 operations it applies explicit sign/zero-extension rules before reusing generic emitters; for ALU64 it emits native MIPS64 operations directly. `build_prologue` initializes the tail-call counter, marks special registers as clobbered if used, computes stack layout, saves callee-saved registers, and initializes the zero-extension constant register. `build_epilogue` restores registers, releases stack, and returns through the selected destination register.

## Dependencies
Uses kernel BPF headers, MIPS ISA feature flags from `<asm/cpu-features.h>` and `<asm/isa-rev.h>`, low-level instruction emit support from `<asm/uasm.h>`, and shared backend helpers from `bpf_jit_comp.h`. It also depends on layout details of `struct bpf_array` and `struct bpf_prog` for tail-call lowering.

## Integration Points
The file is one half of the MIPS BPF JIT implementation, selected for 64-bit CPUs by shared code outside this file. It must match verifier assumptions such as `verifier_zext`, the ABI used by in-kernel helper functions, and the BPF tail-call and atomic semantics expected by the core BPF runtime.

## Risks
Correctness depends on subtle ISA differences such as `mips64r2/r6` byte-swap and division variants, plus the special zero-extension register used when the verifier does not inject zext operations. Tail-call skip size is hard-coded against the prologue shape. Any mismatch in saved-register accounting, helper-call register preservation, or stack alignment would corrupt generated programs.

## Test/Build Signals
Primary build signals are successful compilation for MIPS64 configurations across ISA revisions. Strong runtime signals would come from BPF selftests that stress ALU32 zero-extension behavior, helper calls, tail calls, atomics, endian ops, and verifier-generated zext expectations on 64-bit MIPS systems.
