# Research: sources/linux/arch/arm64/include/asm/vdso/vsyscall.h

## Purpose
- Adds ARM64-specific vDSO clock datapage adjustments before pulling in the asm-generic vDSO syscall support.

## Important APIs/data structures
- `VDSO_PRECISION_MASK` defines the mask written into the vDSO clock structure.
- `__arch_update_vdso_clock(struct vdso_clock *vc)` updates `vc->mask` and is then exported to the generic vDSO code via macro aliasing.

## Control flow
- Kernel timekeeping code calls the arch update hook while refreshing the vDSO datapage, after which the generic vsyscall header provides the remaining logic.

## Dependencies
- Depends on the shared vDSO datapage definition and the generic asm-generic vDSO helper implementation.

## Integration points
- This is the ARM64 customization seam for generic vDSO timekeeping update logic.

## Risks
- If the mask encoding stops matching the clocksource expectations, userspace fast paths can compute wrong wrap behavior.

## Test/build signals
- Build signal is successful inclusion order: the generic header is intentionally included after the ARM64 definitions.
