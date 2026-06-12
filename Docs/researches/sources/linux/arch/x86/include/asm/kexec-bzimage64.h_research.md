# Research: sources/linux/arch/x86/include/asm/kexec-bzimage64.h

## Purpose
Declares the file-loader operations object for loading 64-bit bzImage kernels via kexec-file.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_KEXEC_BZIMAGE64_H`

## Control Flow
No local control flow; callers reference the exported `kexec_bzImage64_ops` table.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 7 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by x86 kexec-file support to locate the architecture-specific loader implementation for bzImage payloads.

## Risks
Very small surface, but this symbol is the handoff point between generic kexec-file code and the x86 bzImage loader.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
