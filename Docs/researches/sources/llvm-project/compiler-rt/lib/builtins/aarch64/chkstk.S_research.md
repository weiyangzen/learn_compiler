# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/chkstk.S

## Purpose
Implements the Windows-style AArch64 stack probing helper, named `__chkstk` or `__chkstk_arm64ec`, used before large stack allocations so guard pages are touched in page-size increments.

## Important APIs/Data Structures
Exports `CHKSTK_FUNC` through `DEFINE_COMPILERRT_FUNCTION`. Uses `PAGE_SIZE` 4096 and AArch64 registers, with `x15` holding a byte count/page count input and `x16` used as a probing address derived from `sp`.

## Control Flow
The routine starts from the current stack pointer plus one page, subtracts one page per loop iteration, touches memory with a load, decrements the remaining count, and returns when all requested pages have been probed.

## Dependencies
Includes `../assembly.h` for symbol macros and is gated to `__aarch64__` or `__arm64ec__`. The symbol name depends on `__arm64ec__`.

## Integration Points
Integrated with compiler-generated prologues on targets that use stack probing for large frames, especially Windows ARM64/ARM64EC ABI paths.

## Risks
Risks include off-by-one page probing, clobbering unexpected registers, and mismatching the ABI's expected input register/count units. Page size is fixed at 4096 in this implementation.

## Test/Build Signals
Build signals come from the compiler-rt builtins build selecting this file for the matching target/feature macros, plus unit or ABI tests that link the exported runtime symbol and compare libgcc-compatible behavior. Assembly files also depend on assembler support for the selected ARM/AArch64 ISA extensions, code-state directives, and unwind/property metadata.
