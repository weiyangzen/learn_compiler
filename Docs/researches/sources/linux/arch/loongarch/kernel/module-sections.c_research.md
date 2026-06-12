# Research: sources/linux/arch/loongarch/kernel/module-sections.c

## Purpose
Preprocesses LoongArch module ELF sections so the loader has correctly sized and typed GOT, PLT, PLT index, and optional ftrace trampoline sections before relocations are applied.

## Important APIs/data structures
- `module_emit_got_entry()` and `module_emit_plt_entry()` allocate deduplicated GOT/PLT records inside `mod->arch` section state.
- `module_frob_arch_sections()` is the main loader hook.
- `struct mod_section`, `struct got_entry`, `struct plt_entry`, and `struct plt_idx_entry` are the key architecture-owned section records.

## Control flow
- The code first identifies the `.got`, `.plt`, `.plt.idx`, and optional `.ftrace_trampoline` section headers by name.
- It scans executable `SHT_RELA` sections, sorts relocations, deduplicates by relocation identity, and counts the maximum possible number of PLT and GOT entries.
- It then converts the placeholder sections into `SHT_NOBITS` allocated sections with sizes derived from the counts, initializes entry counters, and sizes the optional ftrace trampoline PLT array.
- During relocation application, helper functions append new GOT/PLT entries on demand and return their addresses.

## Dependencies
- Module loader structures from `<linux/moduleloader.h>`, ftrace constants, and ELF relocation definitions.
- Companion relocation logic in `module.c`, which consumes the section metadata and emission helpers.

## Integration points
- Runs before `apply_relocate_add()` so later relocation handlers can call `module_emit_got_entry()` / `module_emit_plt_entry()` safely.
- Optional `.ftrace_trampoline` sizing enables later ftrace trampoline initialization in module finalization.

## Risks
- A mismatch between counted maxima and actual emitted relocations causes load failures or `BUG_ON`.
- Broken objects with unmatched GOT relocations are explicitly rejected, which is safer than silent corruption.

## Test/build signals
- Load-time success of modules containing far branches, GOT references, or module ftrace trampolines is the practical signal.
- The code emits clear loader errors for missing architecture sections and malformed relocation patterns.
