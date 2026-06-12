# Research: sources/linux/arch/sparc/net/bpf_jit_32.h

## Purpose
Defines the register-number and calling-convention contract shared by the SPARC32 BPF JIT compiler and its assembly load helpers.

## Important APIs/Data Structures
- Register constants such as `G0`, `O0`, `O7`, and aliases like `r_A`, `r_X`, `r_SKB`, `r_SKB_DATA`, and `r_saved_O7`.
- Declares the helper entry labels implemented in `bpf_jit_asm_32.S`, including positive-offset, negative-offset, word, halfword, byte, and MSH loaders.

## Control Flow
- The header selects numeric register IDs for C-side instruction encoding and assembler register names for `.S` sources.
- Comments define the live-register contract used when the JIT emits helper calls.

## Dependencies
- Included by both `bpf_jit_comp_32.c` and `bpf_jit_asm_32.S`.

## Integration Points
- Acts as the ABI glue between emitted JIT code and the out-of-line skb access helpers.

## Risks
- Any mismatch between these aliases and the emitted code or helper assembly would corrupt helper-call state in ways that are difficult to debug.

## Test/Build Signals
- Build signal is consistent compilation of the C emitter and helper assembly against the same register definitions.
