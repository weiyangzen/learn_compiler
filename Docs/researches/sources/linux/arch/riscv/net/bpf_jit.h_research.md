# Research: sources/linux/arch/riscv/net/bpf_jit.h

## Purpose
This header is the shared instruction-emission and context-definition layer for both RISC-V BPF JIT backends. It centralizes register numbering, JIT context state, offset arithmetic, range checks, and the large catalog of raw and compressed RISC-V instruction encoders plus higher-level emission helpers.

## Important APIs/Data Structures
The central state objects are `struct rv_jit_context` and `struct rv_jit_data`, which track the BPF program, emitted instruction buffers, offset table, exception-table state, stack sizing, and arena addresses. Utility APIs include `emit()`, `emitc()`, `rv_offset()`, `epilogue_offset()`, `invert_bpf_cond()`, and numerous integer-range predicates. The rest of the file is an extensive instruction-construction library: raw instruction encoders (`rv_r_insn()`, `rv_i_insn()`, `rv_b_insn()`, etc.), compressed encoders, and many convenience wrappers for arithmetic, loads/stores, atomics, branches, fences, moves, sign/zero extension, and compressed alternatives. It also defines architectural register numbers and helpers such as `rv_ext_enabled()` and `rvc_enabled()`.

## Control Flow
There is no runtime control-flow driver in this header; instead it supplies the primitives used by `bpf_jit_comp32.c`, `bpf_jit_comp64.c`, and `bpf_jit_core.c`. Callers use `emit*()` helpers to append 16-bit or 32-bit instructions into `ctx->insns`, while `ctx->ninsns` tracks length in halfwords. Offset helpers translate BPF branch offsets into emitted RISC-V code offsets using the convergence table in `ctx->offset`.

## Dependencies
The header depends on generic BPF interfaces, RISC-V ISA feature selection via Kconfig and runtime extension detection, and standard kernel helpers like `BUILD_BUG_ON()`, `memset()`, and logging macros. The instruction set coverage changes implicitly with configuration such as `CONFIG_RISCV_ISA_C`.

## Integration Points
This header is the contract shared by the common JIT driver and both RV32/RV64 emitters. It is also where support for newer RISC-V features becomes visible to the JIT backends, including compressed instructions, atomics, and other ISA-specific emit helpers.

## Risks
Because this file defines the raw encoding layer, small mistakes have wide blast radius: incorrect immediate packing, branch-offset encoding, or compressed-instruction eligibility checks would produce silently wrong machine code. The context structure is also shared state across convergence passes, final image construction, and exception-table emission.

## Test/Build Signals
The large number of inline wrappers and compile-time checks are the main build signals. Successful JIT convergence, correct disassembly from `bpf_jit_dump()`, and passing BPF selftests are the practical runtime indicators that the header’s emission helpers match the architecture encoding rules.
