# Research: sources/libunwind/include/remote/mac/ucontext.h

## Purpose
Defines hard-coded offsets into macOS `ucontext_t` and machine-context layouts so remote or cross-environment unwinding code can locate key x86_64 register state without relying on native field names.

## Important APIs/Data Structures
- Offset macros for general registers: `UC_MCONTEXT_GREGS_R8` through `UC_MCONTEXT_GREGS_RIP`.
- `UC_MCONTEXT_FPREGS_PTR` and `UC_MCONTEXT_FPREGS_MEM` identify FP state locations.
- `UC_SIGMASK` and `FPREGS_OFFSET_MXCSR` expose signal mask and MXCSR offsets.
- Includes `<sys/ucontext.h>` to pull in the platform `ucontext_t` declaration.

## Control Flow
No functions are defined. The file contributes numeric offsets that downstream code uses when walking a `ucontext_t` memory block.

## Dependencies
- Depends on the system `sys/ucontext.h` header.
- Assumes the target layout matches the documented macOS x86_64 ABI layout encoded by the constants.

## Integration Points
- Register access helpers can use these offsets to read saved instruction pointer, stack pointer, and callee-saved registers from signal frames or captured contexts.
- Any code reconstructing floating-point state from `ucontext_t` can use the FP pointer and MXCSR offsets.

## Risks
- The offsets are ABI-sensitive and implicitly architecture-specific; if used on a different macOS CPU family or after ABI drift, register extraction will be wrong.
- The header does not self-identify architecture constraints, so misuse relies on callers being disciplined.

## Test/Build Signals
- Build signal: successful inclusion with macOS `sys/ucontext.h`.
- Runtime signal: unwinding through macOS signal or context-based frames should recover correct `RIP`, `RSP`, and preserved registers.
