# Research: sources/linux/arch/arm64/include/asm/vdso/compat_barrier.h

## Purpose
- Supplies AArch32-specific memory barrier macros for the compat vDSO build.

## Important APIs/data structures
- Defines a local `dmb(option)` wrapper and remaps `smp_mb()`, `smp_rmb()`, and `smp_wmb()` to AArch32 barrier encodings.

## Control flow
- The header first enforces that it is not used from an AArch64 build, then undefines any inherited barrier macros and replaces them with compat-safe versions.

## Dependencies
- Depends on being included only by the compat vDSO toolchain path and on the assembler accepting AArch32 `dmb` forms.

## Integration points
- Included by compat vDSO timekeeping code so that its seqlock-style reads use the right architectural barrier instructions.

## Risks
- Using this header from native code is explicitly rejected, because mixing AArch32 barrier definitions into the wrong translation unit would produce wrong code or assembler failures.

## Test/build signals
- The `#error` guard is the primary build signal; successful compat vDSO compilation proves the intended include path.
