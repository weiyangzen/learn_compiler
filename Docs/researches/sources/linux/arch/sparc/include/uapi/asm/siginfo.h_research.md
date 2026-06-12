# Research: sources/linux/arch/sparc/include/uapi/asm/siginfo.h

## Purpose
Adds the SPARC-specific `siginfo_t` band-type override for 64-bit builds and then defers to the generic signal-info ABI.

## Important APIs/Data Structures
- `__ARCH_SI_BAND_T` is defined as `int` for 64-bit SPARC.
- `SI_NOINFO` is defined as `32767` after including `<asm-generic/siginfo.h>`.

## Control Flow
Preprocessor-only customization of the generic signal-info layout/types.

## Dependencies
Depends on `<asm-generic/siginfo.h>`.

## Integration Points
Used by userspace and kernel compatibility paths that expose `siginfo_t` structures on SPARC.

## Risks
Even small type overrides here affect `siginfo_t` layout and therefore signal ABI compatibility.

## Test/Build Signals
Build signal is correct `siginfo_t` compilation for SPARC userland.
