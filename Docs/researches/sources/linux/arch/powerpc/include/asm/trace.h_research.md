# Research: sources/linux/arch/powerpc/include/asm/trace.h

## Purpose
Tracepoint definitions for PowerPC interrupts, hypercalls, RTAS calls, and OPAL calls.

## Important APIs/Data Structures
Key callable entry points include `TP_printk`, `DEFINE_EVENT`, `hcall_tracepoint_regfunc`, `hcall_tracepoint_unregfunc`, `TRACE_EVENT`, `__assign_str`, `be32_to_cpu_array`, `DECLARE_EVENT_CLASS`. Important data structures or enums include `pt_regs`. Important compile-time constants/macros include `TRACE_SYSTEM`, `_TRACE_POWERPC_H`, `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`. Its direct include surface ties it to `linux/tracepoint.h`, `asm/rtas-types.h`, `trace/define_trace.h`.

## Control Flow
There is little standalone runtime logic in the header itself, but it shapes hot patching, tracing, and diagnostic flow. Core code reaches the macros or helpers here exactly at the points where it emits trampolines, logs entry/exit events, patches instructions, or seeds stack-protection state.

## Dependencies
Direct include dependencies are `linux/tracepoint.h`, `asm/rtas-types.h`, `trace/define_trace.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_DOORBELL`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS`, `CONFIG_PPC_POWERNV`, `CONFIG_PPC_64S_HASH_MMU`.

## Integration Points
The file integrates with tracing, static-call, alternative patching, kprobes/uprobes, exception diagnostics, or compiler hardening support, depending on which subsystem includes the header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Patching and tracing headers are risky because incorrect offsets, barriers, or trampolines often fail only under concurrency, livepatch-like patching, or obscure exception paths.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_DOORBELL`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS`, `CONFIG_PPC_POWERNV`, `CONFIG_PPC_64S_HASH_MMU`. Signals include successful tracepoint generation, valid patched instruction sequences, correct stack-canary initialization, or clean probe single-stepping depending on the consumer. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `TP_printk`, `DEFINE_EVENT`, `hcall_tracepoint_regfunc`, `hcall_tracepoint_unregfunc`.
