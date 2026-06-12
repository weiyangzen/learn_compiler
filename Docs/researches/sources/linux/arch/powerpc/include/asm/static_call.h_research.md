# Research: sources/linux/arch/powerpc/include/asm/static_call.h

## Purpose
PowerPC static-call trampoline generator macros that emit patchable call stubs in assembly.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_STATIC_CALL_H`, `__PPC_SCT`, `PPC_SCT_RET0`, `PPC_SCT_DATA`, `ARCH_DEFINE_STATIC_CALL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_NULL_TRAMP`, `ARCH_DEFINE_STATIC_CALL_RET0_TRAMP`, `CALL_INSN_SIZE`.

## Control Flow
There is little standalone runtime logic in the header itself, but it shapes hot patching, tracing, and diagnostic flow. Core code reaches the macros or helpers here exactly at the points where it emits trampolines, logs entry/exit events, patches instructions, or seeds stack-protection state.

## Dependencies


## Integration Points
The file integrates with tracing, static-call, alternative patching, kprobes/uprobes, exception diagnostics, or compiler hardening support, depending on which subsystem includes the header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Patching and tracing headers are risky because incorrect offsets, barriers, or trampolines often fail only under concurrency, livepatch-like patching, or obscure exception paths.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful tracepoint generation, valid patched instruction sequences, correct stack-canary initialization, or clean probe single-stepping depending on the consumer. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
