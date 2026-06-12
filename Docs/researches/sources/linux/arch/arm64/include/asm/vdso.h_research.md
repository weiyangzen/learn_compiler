# Research: sources/linux/arch/arm64/include/asm/vdso.h

## Purpose
- Declares ARM64 vDSO layout constants and symbol-resolution helpers used to locate routines inside the mapped vDSO image.

## Important APIs/data structures
- `__VDSO_PAGES` fixes the ARM64 vDSO size expectation at four pages.
- `VDSO_SYMBOL(base, name)` converts generated offsets from `vdso-offsets.h` into a runtime pointer relative to a mapped image base.
- `vdso_start`, `vdso_end`, `vdso32_start`, and `vdso32_end` name linker-provided image boundaries.

## Control flow
- There is no runtime state machine; callers provide a base address and use generated offsets to compute callable symbol addresses.

## Dependencies
- Depends on generated offset definitions and on linker symbols exported by the vDSO build.

## Integration points
- Used by vDSO installation, alternative patching of the vDSO image, and code that needs to reason about 32-bit versus 64-bit ARM64 vDSO blobs.

## Risks
- Generated offset drift or page-count mismatches will not show up as type errors; they manifest as broken user-space helper entry points.

## Test/build signals
- The strongest signal is successful vDSO generation and any code that includes `generated/vdso-offsets.h` resolving cleanly.
