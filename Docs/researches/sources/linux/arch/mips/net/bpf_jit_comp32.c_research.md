# Research: sources/linux/arch/mips/net/bpf_jit_comp32.c

## Purpose
Implements the eBPF JIT backend for 32-bit MIPS CPUs. It translates verified eBPF instructions into O32 ABI MIPS machine code, including prologue/epilogue generation, helper and tail calls, 64-bit arithmetic emulation on 32-bit registers, atomic operations, and branch lowering.

## Important APIs/Data Structures
`bpf2mips32` maps eBPF 64-bit virtual registers onto MIPS register pairs. `build_prologue`, `build_epilogue`, and `build_insn` are the externally visible compilation entry points used by the shared JIT framework in `bpf_jit_comp.h`. The file relies on `struct jit_context`, `struct bpf_insn`, `struct bpf_prog`, and helpers such as `emit`, `push_regs`, `pop_regs`, `emit_exit`, `setup_jmp_*`, and `finish_jmp`. Internal helpers cover 64-bit ALU, shifts, mul/div/mod, byte swaps, loads/stores, atomics, compare-exchange, helper calls, and tail calls.

## Control Flow
Compilation is organized around per-instruction lowering in `build_insn`. The function decodes opcode classes, selects width-specific helpers, materializes immediates when needed, and emits branch fixups through shared jump helpers. `build_prologue` initializes the tail-call counter, normalizes the incoming context argument, allocates stack, and saves callee state. `build_epilogue` restores state, moves the return value for big-endian O32, and returns. Helper-call and atomic slow paths spill caller-saved registers, arrange ABI arguments, issue `jalr`, and restore state afterward.

## Dependencies
Depends on kernel BPF headers, `linux/math64.h` for 64-bit division support, MIPS ISA feature macros, and the shared JIT support header `bpf_jit_comp.h`. It also depends on CPU capability flags such as `cpu_has_llsc`, `cpu_has_mips32r2`, and endianness conditionals to choose safe instruction sequences.

## Integration Points
This file plugs into the generic MIPS BPF JIT flow via the shared declarations in `bpf_jit_comp.h`. Generated code must obey verifier guarantees like `verifier_zext`, ABI calling rules for helper functions, and shared BPF runtime contracts for tail calls, atomics, and frame-pointer semantics. It also interacts with in-kernel helper symbols like `div64_u64` and uses BPF object layouts such as `struct bpf_array` and `struct bpf_prog`.

## Risks
The file is architecture-sensitive and easy to break with small ABI mistakes: register-pair ordering varies with endianness, O32 stack rules reserve argument space, and several operations require CPU-feature-specific fallbacks. Tail-call prologue skip bytes must stay synchronized with the actual emitted prologue. Atomic fallbacks and 64-bit arithmetic helpers are correctness-critical because they mix LL/SC paths, helper calls, and manual carry propagation.

## Test/Build Signals
Build signals are primarily compile coverage under MIPS 32-bit configurations with different ISA revision options and `CONFIG_CPU_R4000_WORKAROUNDS`. Useful runtime signals would be BPF selftests covering ALU32/ALU64 ops, helper calls, tail calls, atomics, endian conversions, and branch-heavy programs on both big- and little-endian MIPS32 targets.
