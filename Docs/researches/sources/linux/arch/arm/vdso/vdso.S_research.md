# Research: sources/linux/arch/arm/vdso/vdso.S

## Purpose
This assembly file embeds the built ARM vDSO shared object into the kernel image as a page-aligned read-only data blob and exports its start and end symbols.

## Important APIs/data structures
- Global symbols `vdso_start` and `vdso_end`.
- `.incbin "arch/arm/vdso/vdso.so"`: direct inclusion of the linked vDSO binary.
- `.section .data..ro_after_init` and `PAGE_SIZE` alignment directives.

## Control flow
No runtime instruction flow. At assembly/link time it page-aligns the region, includes the final `vdso.so` bytes, aligns again, and exposes the resulting bounds to the rest of the kernel.

## Dependencies
- Generated artifact `arch/arm/vdso/vdso.so`.
- Page-size definitions from `<asm/page.h>`.
- Standard linkage/init headers.

## Integration points
- Consumed by ARM kernel vDSO setup code elsewhere that maps the embedded image into user space.
- Depends on the vDSO build pipeline producing `vdso.so` first.

## Risks
- Incorrect alignment or stale embedded content would break user-space mapping assumptions.
- Because it uses `incbin`, missing build dependencies would manifest as assembler failures.

## Test/build signals
- Successful assembly after `vdso.so` exists.
- Kernel symbols `vdso_start`/`vdso_end` should delimit a page-aligned blob.
