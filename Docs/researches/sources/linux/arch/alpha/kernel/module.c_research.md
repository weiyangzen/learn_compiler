# Research: sources/linux/arch/alpha/kernel/module.c

## Purpose
This file contains Alpha-specific kernel module loader support, primarily sizing and populating the GOT required by Alpha relocations and applying Alpha ELF64 relocation types during module load.

## Important APIs/Data Structures
- `struct got_entry`: temporary per-symbol/addend chain used while sizing the GOT.
- `process_reloc_for_got()`: scans one relocation and assigns/reuses a GOT slot for `R_ALPHA_LITERAL`.
- `module_frob_arch_sections()`: pre-processes module ELF sections, finds `.got`, sizes it, and stores the GOT section index in `me->arch.gotsecindex`.
- `apply_relocate_add()`: applies Alpha RELA relocations to the loaded module image.
- Handles relocation types such as `R_ALPHA_REFLONG`, `REFQUAD`, `GPREL32`, `LITERAL`, `GPDISP`, `BRADDR`, `BRSGP`, `SREL32`, `SREL64`, `GPRELHIGH`, `GPRELLOW`, and `GPREL16`.

## Control Flow
Before final relocation, `module_frob_arch_sections()` scans section headers to find the symbol table and `.got` section, allocates one `got_entry` head per symbol, then iterates every RELA section to discover all unique `R_ALPHA_LITERAL` addends. It records GOT offsets by temporarily encoding them into high bits of `r_info` and converts `.got` into a `SHT_NOBITS` section sized to the required entries. During actual load, `apply_relocate_add()` iterates relocations in a target section, computes the symbol value plus addend, and patches the target location according to relocation type. Overflow or unsupported relocation types abort module loading with `-ENOEXEC`.

## Dependencies
- ELF/module-loader interfaces from `<linux/moduleloader.h>` and `<linux/elf.h>`.
- Module memory and metadata from `<linux/vmalloc.h>`, `<linux/slab.h>`, and `struct module`.
- Alpha relocation constants and ELF conventions from included headers.

## Integration Points
- Called by the generic module loader during Alpha module load.
- Persists Alpha-specific state in `me->arch.gotsecindex`.
- Relocation application touches final module text/data images directly.

## Risks
- The GOT-offset encoding trick reuses unused bits of `r_info`; it is compact but non-obvious and tightly coupled to Alpha relocation encoding.
- Relocation overflow checks are essential; wrong arithmetic would silently generate invalid branches or GP-relative references.
- Unsupported or malformed module ELF input is only caught at load time.
- The code assumes `.got` exists in the module image; absence is treated as a hard error.

## Test/Build Signals
- Build signals: Alpha module-loader support compiles only if relocation constants and `struct module` arch fields match expectations.
- Runtime signals: module load failures report missing `.got`, missing symbol table, unknown relocation types, or relocation overflow diagnostics.
- No local tests are present; validation is successful loading/unloading of Alpha modules with literal/GP-relative relocations.
