# Research: sources/linux/arch/sparc/include/asm/perf_event.h

## Purpose
Minimal SPARC perf-event glue used to capture caller register state for perf sampling and callchain collection.

## Important APIs/Data Structures
- Key macros/constants: `perf_arch_fetch_caller_regs`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<asm/ptrace.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
