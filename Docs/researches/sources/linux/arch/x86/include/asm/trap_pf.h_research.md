# Research: sources/linux/arch/x86/include/asm/trap_pf.h

## Purpose
Defines the x86 page-fault error-code bit contract shared by page-fault handlers, diagnostics, and signal-generation paths.

## Important APIs/Data Structures
The file consists of `enum x86_pf_error_code`, mapping architectural fault bits to names such as `X86_PF_PROT`, `X86_PF_WRITE`, `X86_PF_USER`, `X86_PF_RSVD`, `X86_PF_INSTR`, `X86_PF_PK`, `X86_PF_SHSTK`, `X86_PF_SGX`, and `X86_PF_RMP`. These are pure flag constants built with `BIT()`.

## Control Flow
There is no executable flow in this header. The control-flow implication is external: page-fault paths decode the hardware error code with these flags to branch between missing-page, protection, user/kernel, instruction-fetch, pkey, shadow-stack, SGX, and RMP-violation handling.

## Dependencies
Only `linux/bits.h` is required for `BIT()`. The semantics come directly from x86 architectural page-fault encoding.

## Integration Points
The constants are consumed by trap handlers, fault reporting, memory-management code, and any arch code that needs to distinguish special page-fault classes. `asm/traps.h` includes this header directly.

## Risks
Because the file is the authoritative symbolic mapping, any architectural bit drift would silently misclassify faults everywhere. Consumers also need to remember that some bits are mutually orthogonal extensions rather than a simple exclusive reason code.

## Test/Build Signals
Build signal is minimal because this is a standalone constant definition header. Runtime confidence comes from correct page-fault decoding and reporting on features like PKU, shadow stacks, SGX, or SNP/TDX RMP faults.
