# Research: sources/linux/arch/powerpc/include/asm/stackprotector.h

## Purpose
Early stack-canary initialization helper that seeds per-task and per-PACA canaries during boot. The header comment frames it as GCC stack protector support Initialize the stackprotector canary value NOTE: this must only be called from functions that never return,.

## Important APIs/Data Structures
Key callable entry points include `boot_init_stack_canary`. Important compile-time constants/macros include `_ASM_STACKPROTECTOR_H`. Its direct include surface ties it to `asm/reg.h`, `asm/current.h`, `asm/paca.h`.

## Control Flow
There is little standalone runtime logic in the header itself, but it shapes hot patching, tracing, and diagnostic flow. Core code reaches the macros or helpers here exactly at the points where it emits trampolines, logs entry/exit events, patches instructions, or seeds stack-protection state.

## Dependencies
Direct include dependencies are `asm/reg.h`, `asm/current.h`, `asm/paca.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`.

## Integration Points
The file integrates with tracing, static-call, alternative patching, kprobes/uprobes, exception diagnostics, or compiler hardening support, depending on which subsystem includes the header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Patching and tracing headers are risky because incorrect offsets, barriers, or trampolines often fail only under concurrency, livepatch-like patching, or obscure exception paths.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`. Signals include successful tracepoint generation, valid patched instruction sequences, correct stack-canary initialization, or clean probe single-stepping depending on the consumer. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `boot_init_stack_canary`.
