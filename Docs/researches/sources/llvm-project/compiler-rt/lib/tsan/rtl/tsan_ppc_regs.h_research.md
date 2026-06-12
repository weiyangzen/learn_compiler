# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_ppc_regs.h

## Purpose
This header maps PowerPC register names to numeric register identifiers for assembly macro compatibility. It lets the PPC64 assembly file use symbolic register names with sanitizer assembly/CFA macros.

## Important APIs/Data Structures
The file consists entirely of preprocessor definitions for integer registers `r0` through `r31`, floating-point registers `f0` through `f31`, and vector registers `v0` through `v31`.

## Control Flow
There is no runtime control flow. The preprocessor expands register identifiers before the assembler sees the PPC64 setjmp interceptor source.

## Dependencies
The header has no includes and no namespace. Its only direct consumer in this work item is `tsan_rtl_ppc64.S`.

## Integration Points
`tsan_rtl_ppc64.S` includes this header before emitting PowerPC assembly that saves general, floating-point, and vector registers into jmp_buf-compatible slots.

## Risks
The definitions are global macros with very short names. They are suitable for assembly sources but would be dangerous in normal C/C++ translation units. Incorrect numbering would break unwind annotations or saved register layouts.

## Test/Build Signals
The relevant signal is successful assembly of the PPC64 runtime. Functional tests are indirect: setjmp/sigsetjmp interception on PPC64 must preserve nonvolatile register state and produce correct stack tracking.
