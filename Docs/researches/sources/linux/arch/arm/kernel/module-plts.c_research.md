# Research: sources/linux/arch/arm/kernel/module-plts.c

## Purpose
Builds and manages ARM module Procedure Linkage Table entries so module call/jump relocations that exceed direct branch range can still resolve correctly.

## Important APIs/Data Structures
Key entry points are `get_module_plt`, `module_frob_arch_sections`, and `in_module_plt`. Core data includes `fixed_plts[]`, `struct mod_plt_sec`, `struct plt_entries`, ELF relocation records, and module arch fields `mod->arch.core/init`.

## Control Flow
`module_frob_arch_sections()` locates `.plt` and `.init.plt`, marks unwind sections executable when necessary, sorts executable-section relocations, counts required PLT entries, and rewrites the PLT section headers as allocated executable `SHT_NOBITS` regions sized for the needed entries. At relocation time, `get_module_plt()` reuses preallocated fixed entries or the most recent matching veneer when possible, otherwise allocates a new LDR/literal slot pair. `in_module_plt()` later checks whether a PC falls within either PLT area.

## Dependencies
Depends on ELF/module loader internals, relocation sorting, ARM opcode endianness helpers, optional dynamic ftrace fixed veneers, and cache-line alignment constants.

## Integration Points
Supports module relocation, dynamic ftrace in modules, and any ARM module callsite that cannot directly branch to its destination because of instruction range limits.

## Risks
PLT sizing relies on relocation analysis and duplicate detection heuristics. Under-counting entries or mishandling relocation encodings corrupts module text or load-time relocation.

## Test/Build Signals
Load-time debug logs show computed PLT sizes. Successful loading and execution of large or far-branching modules is the main runtime validation signal.
