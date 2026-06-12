# Research: sources/linux/arch/csky/include/asm/ftrace.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_FTRACE_H, MCOUNT_INSN_SIZE, HAVE_FUNCTION_GRAPH_FP_TEST, ARCH_SUPPORTS_FTRACE_OPS, MCOUNT_ADDR. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: ftrace_call_adjust. Structures or typed state: dyn_arch_ftrace. Notable macros/constants: __ASM_CSKY_FTRACE_H, MCOUNT_INSN_SIZE, HAVE_FUNCTION_GRAPH_FP_TEST, ARCH_SUPPORTS_FTRACE_OPS, MCOUNT_ADDR. External interfaces referenced or declared: _mcount, ftrace_graph_call.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
It also relies on externally provided symbols such as _mcount, ftrace_graph_call. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
Integration happens when other translation units include the header for constants, inline helpers, or declarations.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
