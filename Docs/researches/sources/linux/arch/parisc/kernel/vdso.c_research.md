# Research: sources/linux/arch/parisc/kernel/vdso.c

## Purpose
Maps the embedded PARISC vDSO image into user processes and prepares the page arrays backing the native and compat special mappings.

## Important APIs/Data Structures
- Functions: `vdso_setup_pages()`, `vdso_init()`.
- Key data structures: `struct vm_area_struct`, `struct vm_special_mapping`, `struct mm_struct`, `struct page`.

## Control Flow
The implementation is organized around vdso_setup_pages, vdso_init. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/slab.h>`, `<linux/elf.h>`, `<linux/timekeeper_internal.h>`, `<linux/compat.h>`, `<linux/nsproxy.h>`, `<linux/time_namespace.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Registers initialization hooks through `arch_initcall(vdso_init)`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Build/runtime hook signal: `arch_initcall(vdso_init)` is present in the source.
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
