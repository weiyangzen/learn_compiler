# Research: sources/linux/arch/mips/net/bpf_jit_comp.h

## Purpose
Declares the shared MIPS eBPF JIT ABI: register naming, jump/descriptor constants, JIT context layout, emission macro, errata helpers, and prototypes shared between common and width-specific backends.

## Important APIs/data structures
- Register constants `MIPS_R_*` define the architectural register map used by the JIT.
- Constants include `MIPS_JMP_MASK`, `JIT_MAX_ITERATIONS`, `JIT_JNSET`, `JIT_JNOP`, and `JIT_DESC_CONVERT`.
- `struct jit_context` tracks the BPF program, descriptor table, target buffer, instruction indices, branch-conversion count, accessed/clobbered registers, and stack accounting.
- `emit(...)` wraps `uasm_i_*` calls and advances `jit_index`.
- Inline helpers `access_reg()` and `clobber_reg()` update JIT state.

## Control flow
There is no standalone runtime flow, but the header defines the contract all JIT translation stages use. Common code updates `jit_context`, and backend-specific code consumes that state while emitting prologues, epilogues, and instruction bodies.

## Dependencies
Depends on BPF program types, the MIPS uasm emitter API, and configuration-specific errata flags for LL/SC and jump workarounds.

## Integration points
Included by `bpf_jit_comp.c` and width-specific backend files. It is the structural link that keeps shared logic and backend emitters consistent.

## Risks
Any mismatch between this contract and backend expectations would corrupt stack accounting, register save policy, or branch conversion. The errata macros also change generated instruction sequences in subtle ways.

## Test/build signals
The header exposes the build-time feature surface for the JIT. Width-specific backends must compile cleanly against it in both 32-bit and 64-bit configurations.
