# Research: sources/linux/arch/riscv/net/bpf_jit_comp32.c

## Purpose
This file is the RV32 BPF JIT backend. It translates eBPF programs into 32-bit RISC-V code while emulating 64-bit BPF register semantics using paired 32-bit halves and stack-backed pseudo-register storage for callee-saved BPF registers.

## Important APIs/Data Structures
The file defines the RV32 stack layout, the `bpf2rv32` register map, stack-slot macros for split 64-bit BPF registers, and helper routines such as `bpf_get_reg64()`, `bpf_put_reg64()`, `emit_alu_i64()`, `emit_alu_r64()`, `emit_branch_r64()`, `emit_load_r64()`, and `emit_store_r64()`. Its public architecture hooks are `bpf_jit_emit_insn()`, `bpf_jit_build_prologue()`, and `bpf_jit_build_epilogue()`.

## Control Flow
The backend first establishes a stack frame that saves callee-saved registers, reserves scratch slots for split BPF registers, and initializes the tail-call counter. During emission, `bpf_jit_emit_insn()` dispatches on BPF opcode class and operation. It materializes immediates, chooses 32-bit versus synthetic 64-bit arithmetic paths, handles branches by translating BPF offsets into RISC-V control flow, emits helper calls and tail-call sequences, and handles loads/stores against the eBPF stack or context. Unsupported operations, notably several RV32 atomic and full 64-bit divide/mod cases, explicitly fail. The epilogue restores registers, forwards return values in `a0/a1`, and has a special tail-call exit path that skips the prologue’s tail-call-counter initialization in the target program.

## Dependencies
This file depends on the common JIT context and encoder layer from `bpf_jit.h`, generic BPF instruction definitions, verifier metadata such as `verifier_zext`, and RISC-V calling convention assumptions. It also depends on the common JIT driver in `bpf_jit_core.c` to allocate images, manage convergence passes, and publish the final code.

## Integration Points
It is the RV32-specific implementation selected by `arch/riscv/net/Makefile`. Generic BPF JIT logic calls its emit/prologue/epilogue hooks through the shared core. It also integrates with helper-call/tail-call mechanics and stack-depth information produced by the verifier.

## Risks
The main complexity is representing 64-bit BPF values on a 32-bit ISA. Errors in half ordering, sign extension, carry propagation, or stack-backed register handling would create hard-to-debug semantic mismatches. Unsupported opcodes are explicitly rejected, so feature gaps are deliberate but can still surprise callers if not filtered earlier.

## Test/Build Signals
The clearest build/runtime signals are successful compilation on non-RV64 targets and correct execution of RV32 BPF selftests. Unsupported opcodes produce `pr_info_once()` or `pr_err()` diagnostics, which are useful negative signals during bring-up.
