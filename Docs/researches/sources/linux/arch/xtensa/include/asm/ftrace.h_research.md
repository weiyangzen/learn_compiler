# Research: sources/linux/arch/xtensa/include/asm/ftrace.h

## Purpose
Defines Xtensa ftrace call-site conventions and low-level tracing ABI helpers.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `return_address`, `_mcount`.
- Important macros/constants include `_XTENSA_FTRACE_H`, `ftrace_return_address`, `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `mcount`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `MCOUNT_ADDR`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `asm/processor.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_FUNCTION_TRACER`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/processor.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_FTRACE_H`, `ftrace_return_address`, `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `mcount`.
- Configuration sensitivity is visible through `CONFIG_FUNCTION_TRACER`.
