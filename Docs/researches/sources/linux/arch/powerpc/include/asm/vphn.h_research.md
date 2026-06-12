# Research: sources/linux/arch/powerpc/include/asm/vphn.h

## Purpose
Declares constants and the hypercall interface for Virtual Processor Home Node associativity queries.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VPHN_H, VPHN_REGISTER_COUNT, VPHN_ASSOC_BUFSIZE, VPHN_FLAG_VCPU, VPHN_FLAG_PCPU
- Exported declarations: long hcall_vphn(unsigned long cpu, u64 flags, __be32 *associativity);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _ASM_POWERPC_VPHN_H, VPHN_REGISTER_COUNT, VPHN_ASSOC_BUFSIZE, VPHN_FLAG_VCPU, VPHN_FLAG_PCPU

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Its main dependency surface is local architecture headers and generic kernel helpers.

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
