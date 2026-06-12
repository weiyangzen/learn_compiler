# Research: sources/linux/arch/powerpc/include/asm/crash_reserve.h

## Purpose
Defines PowerPC crash-kernel reservation alignment and the arch override for generic crashkernel iomem registration.

## Important APIs/data structures
`CRASH_ALIGN` pins crash-kernel regions to `PAGE_SIZE`. When generic crashkernel reservation is enabled, `arch_add_crash_res_to_iomem()` is defined to return `false`.

## Control flow
There is no dynamic branching beyond config gating. Generic crash reservation code consults `arch_add_crash_res_to_iomem()` and gets a fixed "do not add" answer on PowerPC.

## Dependencies
Depends on `PAGE_SIZE` from prior includes and `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION`.

## Integration points
Used by kexec/crashkernel reservation paths.

## Risks
The alignment rule is simple, but the hardcoded iomem answer is a policy decision. If platform behavior changes, this header would need to track it.

## Test/build signals
Build signals are crashkernel code compiling with the arch hook visible. Runtime confidence comes from successful crashkernel reservation and kdump setup.
