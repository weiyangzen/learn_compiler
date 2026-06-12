# Research: sources/linux/arch/x86/include/asm/vdso/vsyscall.h

## Purpose
This header defines the x86 vDSO page layout, especially the placement of auxiliary vclock pages used by paravirtual and Hyper-V timing backends.

## Important APIs/data structures
- `__VDSO_PAGES` sets the total x86 vDSO page count to 6.
- `VDSO_NR_VCLOCK_PAGES` reserves 2 of those pages for clock data.
- `VDSO_VCLOCK_PAGES_START(_b)` computes the base address of the vclock-page area relative to a mapped vDSO base.
- `VDSO_PAGE_PVCLOCK_OFFSET` and `VDSO_PAGE_HVCLOCK_OFFSET` define the per-backend page offsets.
- The header then includes `asm-generic/vdso/vsyscall.h` after establishing the x86-specific constants.

## Control flow
There is no executable logic. The important sequencing rule is compile-time: x86-specific layout macros must be defined before pulling in the generic vDSO/vsyscall header so the generic code can derive the final mapping layout correctly.

## Dependencies
- Includes `vdso/datapage.h` and `asm/vgtod.h` for vDSO time data declarations.
- Includes `asm-generic/vdso/vsyscall.h`, which consumes the layout macros defined here.
- Relies on `PAGE_SIZE`.

## Integration points
- vDSO mapping code uses these constants to lay out the text, data, and auxiliary clock pages in a process address space.
- The time helpers in `gettimeofday.h` depend on the corresponding pvclock and hvclock pages being placed at these offsets.

## Risks
- Layout changes are ABI-sensitive. A wrong page count or offset would disconnect userspace code from the expected shared clock pages.
- The include-order requirement is explicit; moving the generic include above the macro definitions would break the configuration silently.

## Test/build signals
- Build signal: generic vDSO code should resolve the x86 layout macros during inclusion.
- Runtime signal: paravirtual and Hyper-V time reads should access the expected shared pages without page faults when the vDSO is mapped.
