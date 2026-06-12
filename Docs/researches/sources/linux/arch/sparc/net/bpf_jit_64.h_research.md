# Research: sources/linux/arch/sparc/net/bpf_jit_64.h

## Purpose
Provides SPARC64 register-number definitions used by the 64-bit BPF JIT instruction emitter.

## Important APIs/Data Structures
- Numeric register IDs for global, out, local, and in registers, including `G0`-`G7`, `O0`-`O7`, `L0`-`L7`, and `I0`-`I7`.

## Control Flow
- The header is purely declarative: the compiler backend includes it so emitter macros can encode SPARC64 instructions symbolically.

## Dependencies
- Included by `bpf_jit_comp_64.c`.

## Integration Points
- Serves as a compact ISA vocabulary for the 64-bit JIT backend.

## Risks
- Even one incorrect register number would make the generated machine code wrong while still compiling cleanly.

## Test/Build Signals
- Build signal is successful compilation of the 64-bit JIT emitter with consistent instruction-encoding macros.
