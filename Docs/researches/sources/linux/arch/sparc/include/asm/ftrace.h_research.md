# Research: sources/linux/arch/sparc/include/asm/ftrace.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _ASM_SPARC64_FTRACE.

## Important APIs And Data Structures
Primary callable symbols include `ftrace_call_adjust()`. Externally declared helpers or entry points include `_mcount()`, `prepare_ftrace_return()`. Named data structures exposed or defined here include `struct dyn_arch_ftrace`. Important macros/constants include `_ASM_SPARC64_FTRACE`, `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `HAVE_FUNCTION_GRAPH_FP_TEST`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Dependencies are implicit in the surrounding architecture subtree and the symbols imported through includes.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
