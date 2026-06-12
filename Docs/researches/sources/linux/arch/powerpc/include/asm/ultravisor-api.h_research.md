# Research: sources/linux/arch/powerpc/include/asm/ultravisor-api.h

## Purpose
Ultravisor hypercall opcode and return-code definitions for secure-VM operations. The header comment frames it as Ultravisor API Return codes opcodes.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_ULTRAVISOR_API_H`, `U_BUSY`, `U_FUNCTION`, `U_NOT_AVAILABLE`, `U_P2`, `U_P3`, `U_P4`, `U_P5`. Its direct include surface ties it to `asm/hvcall.h`.

## Control Flow
This header is primarily declarative, so it influences control flow by constraining how callers encode state, choose architecture branches, and sequence follow-on low-level operations.

## Dependencies
Direct include dependencies are `asm/hvcall.h`.

## Integration Points
The header integrates through the architecture subsystems that include it for constants, inline helpers, or ABI layout rather than through a standalone implementation file.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
