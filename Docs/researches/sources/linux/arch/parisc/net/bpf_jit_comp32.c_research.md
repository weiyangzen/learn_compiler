# Research: sources/linux/arch/parisc/net/bpf_jit_comp32.c

## Purpose
This file implements the 32-bit PA-RISC backend for the eBPF JIT. It translates verifier-approved BPF instructions into HPPA32 machine code, including stack layout, register mapping, constant materialization, branching, helper-call handling, and function epilogues.

## Important APIs / Data Structures
The key structure is the local `regmap[][2]`, which maps 64-bit BPF registers onto high/low 32-bit HPPA storage locations, mixing real registers with stack slots for callee-saved BPF state. Helpers such as `emit_imm32()`, `emit_imm64()`, `bpf_get_reg64()`, `bpf_put_reg64()`, and `__build_epilogue()` form the core code-generation API inside the backend. Stack constants like `STACK_OFFSET()` and `NR_SAVED_REGISTERS` define the ABI frame layout.

## Control Flow
Translation works by materializing operands into temporary HPPA registers when needed, emitting arithmetic or memory instructions, then storing results back if the logical BPF register is stack-backed. Tail-call and normal-exit handling diverge in `__build_epilogue()`: tail calls jump into the target program after prologue setup, while normal exit restores saved registers, reloads the return pointer, and tears down the frame.

## Dependencies
It includes `linux/bpf.h`, `linux/filter.h`, `linux/libgcc.h`, and the shared `bpf_jit.h`. It also depends on generic helpers declared elsewhere, such as `emit()`, `bpf_jit_emit_insn()`, prologue/epilogue builders, and libgcc-backed division/modulo support.

## Integration Points
`bpf_jit_core.c` drives convergence and final image allocation, then calls into this backend for body emission and prologue/epilogue generation on 32-bit PA-RISC builds. The register conventions and scratch-space layout must line up with kernel helper calling conventions and generic BPF expectations.

## Risks
Because 64-bit BPF state is split into high/low halves, endianness, sign extension, and temporary-register usage are fragile. Mistakes in stack-backed register loads/stores, exit-pointer handling, or tail-call jumps would cause subtle miscompilations rather than immediate build failures.

## Test / Build Signals
This file is exercised when PA-RISC 32-bit kernels enable eBPF JIT compilation. Build health is signaled by successful compilation with libgcc support; runtime signals include successful JIT execution, correct helper-call returns, and stable tail-call behavior.
