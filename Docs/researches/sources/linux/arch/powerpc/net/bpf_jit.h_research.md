# Research: sources/linux/arch/powerpc/net/bpf_jit.h

## Purpose
- Defines the shared interface, code-generation context, and instruction-emission macros used by the PowerPC eBPF JIT backends.
- Encapsulates branch-range checks, immediate loading patterns, ABI width differences, and register-usage tracking in one header.

## Important APIs/Data Structures
- Key emission macros include `EMIT`, `PPC_JMP`, `PPC_BCC`, `PPC_LI32`, `PPC_LI64`, and `PPC_LI_ADDR`, which the backends use to synthesize PowerPC instruction streams.
- `struct codegen_context` tracks instruction index, stack sizing, BPF-to-PPC register mapping, exception-table state, arena/private-stack information, and feature bits like `SEEN_FUNC` and `SEEN_TAILCALL`.
- Declares the cross-file JIT entry points implemented by `bpf_jit_comp.c` and width-specific backends.

## Control Flow
- The header's branch macros perform range validation during codegen and return `-ERANGE` if an instruction stream would exceed architectural branch reach.
- Immediate-load helpers account for dummy passes by incrementing `ctx->idx` pessimistically when no image buffer is present, which lets sizing passes converge before final emission.

## Dependencies
- Depends on PowerPC opcode definitions, build-time assertions, and architecture-width configuration such as `CONFIG_PPC64` and ABI v1 function descriptors.
- Consumed by both `bpf_jit_comp.c` and `bpf_jit_comp32.c`, and by the 64-bit backend selected through the Makefile.

## Integration Points
- This header is the shared contract that keeps the multi-pass JIT front-end and the width-specific instruction emitters consistent.
- Its context structure also carries fields used by trampoline generation and exception-table emission in the shared front-end.

## Risks
- Many macros can return from the caller on error, so misuse or assumptions about side effects can make backend control flow hard to reason about.
- The header must encode both 32-bit and 64-bit semantics correctly; a mistake in ABI-specific helpers such as function-descriptor sizing or PACA loading breaks every JITed program on that configuration.
- Because sizing and emission share the same macros, any mismatch between dummy-pass accounting and real instruction count can destabilize pass convergence.

## Test/Build Signals
- Compile-time assertions (`BUILD_BUG`) and explicit branch-range error prints are the strongest direct signals exposed by this header.
- The declared helper set mirrors the build split in `net/Makefile`, which is a useful structural signal for reviewers.
