# Research: sources/linux/arch/arm64/include/asm/xen/page.h

## Purpose
- Acts as the ARM64 arch-local include shim for `xen/arm/page.h`, keeping callers on `asm/...` while reusing the Xen ARM shared definition.

## Important APIs/data structures
- Imports the shared Xen ARM page definitions and adds `xen_kernel_unmapped_at_usr()`, which forwards to `arm64_kernel_unmapped_at_el0()`.

## Control flow
- There is no runtime control flow in this file; preprocessing immediately forwards inclusion to the shared Xen ARM header.

## Dependencies
- Depends on `xen/arm/page.h` plus `asm/mmu.h` for the ARM64 EL0 unmap helper.

## Integration points
- Lets generic Xen page-management code query whether the ARM64 kernel uses the EL0-unmapped layout.

## Risks
- Any divergence between the shim path and the shared Xen ARM header structure breaks builds quickly because there is no compatibility logic here.

## Test/build signals
- Build signal is purely compile-time: successful inclusion from Xen-enabled ARM64 compilation units proves the shim path is valid.
