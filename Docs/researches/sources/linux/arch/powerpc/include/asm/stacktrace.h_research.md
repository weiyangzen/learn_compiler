# Research: sources/linux/arch/powerpc/include/asm/stacktrace.h

## Purpose
Minimal stack-trace helper declaration for dumping user instructions around a register state. The header comment frames it as Stack trace functions.

## Important APIs/Data Structures
Key callable entry points include `show_user_instructions`. Important compile-time constants/macros include `_ASM_POWERPC_STACKTRACE_H`.

## Control Flow
There is little standalone runtime logic in the header itself, but it shapes hot patching, tracing, and diagnostic flow. Core code reaches the macros or helpers here exactly at the points where it emits trampolines, logs entry/exit events, patches instructions, or seeds stack-protection state.

## Dependencies


## Integration Points
The file integrates with tracing, static-call, alternative patching, kprobes/uprobes, exception diagnostics, or compiler hardening support, depending on which subsystem includes the header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Patching and tracing headers are risky because incorrect offsets, barriers, or trampolines often fail only under concurrency, livepatch-like patching, or obscure exception paths.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful tracepoint generation, valid patched instruction sequences, correct stack-canary initialization, or clean probe single-stepping depending on the consumer. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `show_user_instructions`.
