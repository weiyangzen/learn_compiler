# Research: sources/gcc/libitm/config/generic/asmcfi.h

## Purpose
Abstracts assembler call-frame information directives behind macros so target assembly files can emit unwind metadata when supported and degrade to no-ops otherwise. It keeps the per-architecture `sjlj.S` files readable and portable across assemblers.

## Important APIs/Data Structures
Defines macros such as `cfi_startproc`, `cfi_endproc`, `cfi_adjust_cfa_offset`, `cfi_def_cfa`, `cfi_rel_offset`, `cfi_offset`, `cfi_restore`, and `cfi_undefined`. There are no runtime data structures; this is build-time assembly glue.

## Control Flow
At preprocess time, the header either maps each macro to the real `.cfi_*` directive when `HAVE_AS_CFI_PSEUDO_OP` and `__GCC_HAVE_DWARF2_CFI_ASM` are present, or to an empty expansion otherwise. Assembly files then use the same source regardless of toolchain capability.

## Dependencies
Depends on `config.h` for the assembler capability define. Every `config/*/sjlj.S` file that emits unwind metadata includes this header.

## Integration Points
This header links configure-time feature detection to architecture-specific begin/longjmp assembly. Correct unwind metadata helps debuggers, exception propagation, and stack analysis remain sensible around transactional entry stubs.

## Risks
If assembler support is misdetected, the build may either fail on `.cfi` directives or silently omit unwind metadata. The latter is especially subtle because runtime behavior may mostly work while debugging, unwinding, or exception handling degrades.

## Test/Build Signals
Builds with and without assembler CFI support are the main validation modes. Runtime tests involving unwinding through transactional frames provide the strongest confirmation that the emitted directives are correct.
