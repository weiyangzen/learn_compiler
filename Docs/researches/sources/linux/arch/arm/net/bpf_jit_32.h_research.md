# Research: sources/linux/arch/arm/net/bpf_jit_32.h

## Purpose
This header defines the ARM instruction encodings, register numbers, condition codes, and constructor macros used by the ARM eBPF JIT implementation.

## Important APIs/Data Structures
- Enumerates ARM register IDs (`ARM_R0` through `ARM_PC`) and condition codes (`ARM_COND_*`).
- Defines base instruction bit patterns such as `ARM_INST_ADD_R`, `ARM_INST_LDR_I`, `ARM_INST_BX`, `ARM_INST_UDIV`, `ARM_INST_UDF`, and many others.
- Macro builders like `ARM_ADD_R`, `ARM_MOV_I`, `ARM_LDR_R`, `ARM_PUSH`, `ARM_POP`, `ARM_B`, `ARM_BLX_R`, and shift/load-store helpers construct final 32-bit instruction words.
- Provides the undefined-instruction opcode used to fill padding/fault holes in generated JIT images.

## Control Flow
- There is no runtime control flow; this header is a declarative encoding layer.
- The JIT compiler composes instruction words by applying these macros during emission rather than hard-coding bit arithmetic at every call site.

## Dependencies
- Consumed primarily by [`sources/linux/arch/arm/net/bpf_jit_32.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/net/bpf_jit_32.c).
- Relies only on preprocessor arithmetic and does not include external kernel headers itself in the sampled portion.

## Integration Points
- Serves as the private ISA-definition layer for the ARM eBPF JIT.
- Changes here directly affect every emitted instruction sequence in the compiler source.

## Risks
- Encoding macros are low-level and error-prone; one incorrect constant can miscompile many BPF instructions while still producing buildable code.
- The file mixes architectural facts with JIT policy choices such as the undefined fault opcode, so changes need ARM ISA awareness.
- Because it is a header-only macro layer, mistakes may surface far away in generated code rather than at compile time.

## Test/Build Signals
- Build signal is successful compilation of the JIT implementation using these macros.
- Runtime validation depends on JIT selftests producing correct machine code and `validate_code` not seeing unresolved UDF placeholders.
- No direct tests live in the header.

