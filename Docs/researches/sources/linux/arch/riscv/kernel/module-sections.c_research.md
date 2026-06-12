# Research: sources/linux/arch/riscv/kernel/module-sections.c

## Purpose
Prepares architecture-specific GOT and PLT module sections for RISC-V by counting required entries, deduplicating relocation demands, and resizing empty placeholder sections.

## Important APIs/Data Structures
- Entry emitters `module_emit_got_entry()` and `module_emit_plt_entry()`.
- Relocation utilities `cmp_rela()`, `duplicate_rela()`, `count_max_entries()`, `rela_needs_plt_got_entry()`.
- Main hook `module_frob_arch_sections()`.
- Operates on `struct mod_section`, `struct got_entry`, and `struct plt_entry`.

## Control Flow
The main hook first discovers the `.plt`, `.got`, and `.got.plt` section headers. It then scans executable RELA sections, copies only the relocations that can demand GOT/PLT entries into scratch storage, sorts them so duplicates become adjacent, counts unique PLT/GOT needs, and finally rewrites the three placeholder sections into `SHT_NOBITS` allocation sections sized for the maximum required entries.

## Dependencies
Depends on ELF/module loader definitions, sort support, and helper functions/macros from the RISC-V module loader code.

## Integration Points
Runs before relocation application in `module.c`, which later fills the prepared sections as relocation handlers request new GOT/PLT entries.

## Risks
- Missing `.plt`, `.got`, or `.got.plt` sections abort module loading.
- The deduplication logic assumes sorted duplicates are adjacent and that only executable relocations need arch PLT/GOT handling.

## Test/Build Signals
- Runtime errors print explicit missing-section diagnostics.
- Successful sizing of `sh_size`, `sh_flags`, and entry counters is the precondition for later relocation success.
