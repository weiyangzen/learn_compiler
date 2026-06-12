# Research: sources/linux/arch/sparc/include/asm/opcodes.h

## Purpose
Defines assembler-time encodings for SPARC crypto/checksum instructions and a set of fixed register-move opcodes used by low-level assembly.

## Important APIs/Data Structures
- Encoding macros `F3F`, `FPD_ENCODE`, `RS1`, `RS2`, `RS3`, `RD`, `IMM5_0`, and `IMM5_9`.
- Instruction-emission macros for CRC32C, MD5, SHA1, SHA256, SHA512, AES, DES, and Camellia primitives.
- Fixed `.word` macros for several register/floating-point move patterns.

## Control Flow
Assembly code includes this header and expands the macros into literal instruction words, allowing code to use crypto opcodes even if the assembler lacks symbolic mnemonics.

## Dependencies
- Pure preprocessor/assembler header.

## Integration Points
Optimized crypto routines and checksum implementations on SPARC use these macros in assembly sources.

## Risks
Literal opcode headers are brittle: one wrong field encoding silently emits a different instruction. Comments and naming need to stay synchronized with hardware specs.

## Test/Build Signals
Build signal is successful assembly of crypto routines. Runtime signals are correct cryptographic/checksum outputs on CPUs supporting these instructions.
