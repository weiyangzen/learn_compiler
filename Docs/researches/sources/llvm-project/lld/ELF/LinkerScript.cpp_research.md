# Research: sources/llvm-project/lld/ELF/LinkerScript.cpp

## Purpose
`LinkerScript.cpp` implements the evaluator and layout engine for ELF linker scripts. It groups input sections, handles script-defined symbols and expressions, places orphans, assigns output addresses and load addresses, creates PHDR mappings, manages MEMORY regions, supports non-contiguous region spilling, and reports script/layout errors.

## Important APIs/Data Structures
- `getOutputSectionName` maps input section names to default output section names, including relocation-section naming for `--emit-relocs`/`-r`, COMMON-to-`.bss`, and GNU ld-like grouping when no `SECTIONS` command exists.
- `ExprValue::getValue`, `getSecAddr`, and `getSectionOffset` resolve absolute or section-relative expression values.
- `createOutputSection` and `getOrCreateOutputSection` allocate and cache `OutputDesc` records.
- `addSymbol`, `declareSymbol`, `assignSymbol`, and `processSymbolAssignments` manage linker-script-defined symbols across early declaration and final assignment.
- `computeInputSections`, `createInputSectionList`, `processSectionCommands`, and `discard` match sections, implement `/DISCARD/`, constraints, `SUBALIGN`, section classes, and potential spills.
- `addOrphanSections` creates or reuses output sections for unmatched inputs.
- `assignOffsets`, `assignAddresses`, `spillSections`, and `erasePotentialSpillSections` perform layout, symbol sizing, byte commands, memory-region expansion, and overflow-driven section movement.
- `createPhdrs`, `getPhdrIndices`, `allocateHeaders`, and `needsInterpSection` implement PHDRS and ELF/program-header placement.

## Control Flow
The script engine first declares symbols that LTO and normal symbol resolution must know. It processes section commands to bind live input sections to output sections and section classes, marks discarded sections dead, applies constraints, and handles overwrite commands. Orphan sections are inserted before or after scripted commands depending on whether a `SECTIONS` command exists. After output sections are sorted, memory regions and inherited PHDRS are attached. Address assignment initializes the location counter, walks top-level commands, assigns output section addresses, evaluates assignments and byte commands, aligns and sizes input sections, and records convergence information. If MEMORY regions overflow and spill candidates exist, sections are moved to later placeholders and layout repeats. Final checks report recorded backward-dot errors and memory/LMA overflows.

## Dependencies
This implementation depends on configuration, input file and section models, output sections, symbol table, synthetic sections, target hooks, writer helpers, lld common string/context utilities, LLVM STL helpers, ELF constants, casting, error handling, and time profiling.

## Integration Points
`InputSectionBase::parent` is set here and later consumed by output section layout, writer, map files, and GC. `ctx.inputSections`, `ctx.outputSections`, `ctx.in.*` synthetic sections, and `ctx.out.*` headers are mutated or queried. Symbol table APIs insert script-defined and script-referenced symbols. `MarkLive` reads `keptSections` and `referencedSymbols`. `MapFile` reuses command strings and assigned addresses/sizes. Target-specific alignment synthesis is invoked during address assignment for RISC-V and LoongArch relocatable relaxation.

## Risks
Layout is multi-pass and stateful; `AddressState`, `dot`, memory-region `curPos`, output-section size, and symbol values must be reset consistently. Sections can be matched more than once under non-contiguous regions, creating spill placeholders whose semantics are restricted around `/DISCARD/`, INSERT, and classes. Orphan placement must preserve relocation-section relationships for `--emit-relocs`. Empty section discard rules intentionally keep expression-bearing or referenced empty sections, so aggressive cleanup can break scripts. PROVIDE and referenced-symbol logic must remain consistent before and after GC.

## Test/Build Signals
Signals include tests for default section grouping, linker-script sorting, `INPUT_SECTION_FLAGS`, `EXCLUDED_FILE`, `ONLY_IF_RO/RW`, `SUBALIGN`, orphan policies, `/DISCARD/`, MEMORY region overflow and spill behavior, PHDRS/FILEHDR/PHDRS allocation, `ADDR`/`LOADADDR`/dot expressions, PROVIDE stability, `--emit-relocs` section naming, CMSE `.gnu.sgstubs` diagnostics, and map output involving script commands.
