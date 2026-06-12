# Research: sources/linux/arch/arm64/include/asm/cfi.h

## Purpose
Provides the minimal arm64 CFI-related definition currently needed by BPF call sites, namely the `__bpfcall` annotation macro.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_ARM64_CFI_H`, `__bpfcall`.

## Control Flow
This header is declarative only; the macro serves as a compatibility surface rather than executing logic.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Used where common code expects an architecture header to define BPF call annotations for control-flow integrity plumbing.

## Risks
Even tiny annotation stubs matter because missing or renamed macros can break architecture-specific BPF/CFI builds unexpectedly.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
