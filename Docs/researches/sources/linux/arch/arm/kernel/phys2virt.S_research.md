# Research: sources/linux/arch/arm/kernel/phys2virt.S

## Purpose
This assembly file patches ARM phys<->virt translation stubs at boot or module-finalization time so they embed the actual `PHYS_OFFSET - PAGE_OFFSET` delta for the running system.

## Important APIs/data structures
- `__fixup_pv_table`: early boot entry used from `head.S`.
- `__fixup_a_pv_table`: internal walker that rewrites table entries.
- `fixup_pv_table`: callable wrapper taking a table start and size.
- Global state objects: `__pv_phys_pfn_offset` and `__pv_offset`.

## Control flow
`__fixup_pv_table` computes the PFN offset and the signed phys/virt delta, stores them in global data, checks the required 2 MiB alignment, then iterates patch records between `__pv_table_begin` and `__pv_table_end`.

`__fixup_a_pv_table` contains separate rewrite logic for Thumb-2 and classic ARM encodings. It patches immediate fields in MOVW/MOV/MVN or ADD/SUB instruction templates so later phys-to-virt and virt-to-phys helper sequences compute correct addresses for the live memory layout. `fixup_pv_table` is the generic wrapper used outside earliest boot, for example from module finalization on `.pv_table` sections.

## Dependencies
- Boot-time register contract from `head.S`.
- ARM assembler macros from `<asm/assembler.h>`.
- Page constants from `<asm/page.h>`.
- Build-time config gates such as `CONFIG_THUMB2_KERNEL`, `CONFIG_ARM_LPAE`, and `CONFIG_CPU_ENDIAN_BE8`.

## Integration points
- Early boot memory setup.
- Module post-processing through `module_finalize()` when `.pv_table` sections exist.
- Any ARM code sequences emitted as patchable phys/virt translation stubs rely on the globals produced here.

## Risks
- Encoding patching is extremely architecture-specific and endian-sensitive.
- The code deadloops on alignment mismatch because the kernel cannot safely continue with wrong translation constants.
- Separate Thumb-2, ARM, and LPAE paths increase maintenance complexity.

## Test/build signals
- Controlled by memory-layout-related ARM configs and assembler conditionals.
- Runtime validation is mostly boot success plus correct low-level address translation; failures can appear as early boot hangs or widespread address corruption.
