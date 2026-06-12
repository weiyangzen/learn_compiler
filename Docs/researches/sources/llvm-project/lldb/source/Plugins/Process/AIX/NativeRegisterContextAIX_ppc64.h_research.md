# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeRegisterContextAIX_ppc64.h

## Purpose
Declares the AIX PowerPC64 native register-context subclass.

## Important APIs/data structures
`NativeRegisterContextAIX_ppc64`, register-set count/access methods, per-register read/write, all-register read/write, register-bank classification helpers, offset calculators, `GPRStorage`, and GPR/FPR buffer hooks.

## Control flow
The class stores either 32-bit or 64-bit GPR storage and exposes only a GPR buffer to the base implementation; floating and vector buffers are currently absent.

## Dependencies
Only compiled under `__powerpc64__`; depends on AIX base register context, PPC64 register enums, and generated PPC64 register-info structs.

## Integration points
This header is included by the ppc64 implementation and selected by the AIX register factory for host ppc64 builds.

## Risks
Preprocessor gating means non-ppc64 builds do not provide this class. Any future FPR/vector implementation must add real buffers and sizes, not only register-set metadata.

## Test/build signals
Successful ppc64 compilation and factory construction confirm the header's integration.
