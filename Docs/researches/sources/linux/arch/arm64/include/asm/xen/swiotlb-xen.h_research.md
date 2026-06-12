# Research: sources/linux/arch/arm64/include/asm/xen/swiotlb-xen.h

## Purpose
- Acts as the ARM64 arch-local include shim for `xen/arm/swiotlb-xen.h`, keeping callers on `asm/...` while reusing the Xen ARM shared definition.

## Important APIs/data structures
- The file itself defines no new types or functions; its effective API surface is the imported `xen/arm/swiotlb-xen.h` header.

## Control flow
- There is no runtime control flow in this file; preprocessing immediately forwards inclusion to the shared Xen ARM header.

## Dependencies
- Depends directly on `xen/arm/swiotlb-xen.h` and inherits that header's ABI and config assumptions.

## Integration points
- Used by generic Xen code that includes `asm/xen/...` and expects the architecture to supply an ARM64-specific binding layer.

## Risks
- Any divergence between the shim path and the shared Xen ARM header structure breaks builds quickly because there is no compatibility logic here.

## Test/build signals
- Build signal is purely compile-time: successful inclusion from Xen-enabled ARM64 compilation units proves the shim path is valid.
