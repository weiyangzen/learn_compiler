# Research: sources/llvm-project/lld/ELF/Arch/AArch64.cpp

## Purpose
This file implements lld's ELF target support for AArch64. It defines relocation classification, relocation writing, PLT/GOT entries, thunk decisions, TLS relaxations, branch-to-branch optimization hooks, BTI/PAC-aware PLT variants, and memory-tagged global symbol handling.

## Important APIs and Data Structures
- `AArch64 : TargetInfo` is the main target implementation. Its constructor sets dynamic relocation types, PLT sizes, TLS relocation types, page defaults, image base, and thunk support.
- `getAArch64Page()` computes the 4 KiB architectural page base used by ADRP relocations.
- `isAArch64BTILandingPad()` disassembles a target instruction enough to recognize BTI/PAC landing pads.
- `scanSectionImpl()` maps input relocation types to lld `RelExpr` values and performs special handling for PLT, GOT, authenticated GOT, TLS LE/IE/TLSDESC, and patch-instruction relocations.
- `getImplicitAddend()` extracts REL-style addends from data words or AArch64 instruction immediates.
- `relocate()` encodes all supported AArch64 relocations into bytes or instruction fields.
- `relocateAlloc()` applies relocations and opportunistic relaxations over allocated sections.
- `AArch64Relaxer` detects and rewrites ADRP+ADD and GOT ADRP+LDR pairs.
- `AArch64BtiPac` subclasses `AArch64` to write BTI/PAC PLT sequences and adjust PLT entry sizes.
- `createTaggedSymbols()` processes `SHT_AARCH64_MEMTAG_GLOBALS_STATIC` sections and marks symbols as tagged only when all uses and definitions are consistently tagged.

## Control Flow
Target selection calls `setAArch64TargetInfo()`, which chooses `AArch64BtiPac` when BTI features or `zPacPlt` are enabled, otherwise plain `AArch64`.

During relocation scanning, `scanSection()` dispatches to little- or big-endian ELF handling. `scanSectionImpl()` loops over raw relocations, reports undefined symbols, gets addends, classifies relocation expressions, sets symbol flags, and records processed relocations. When branch-to-branch optimization is enabled, it sorts recorded relocations by offset.

During output writing, `relocateAlloc()` computes each relocation target value, checks whether memory-tagged symbols must keep GOT indirection, attempts ADRP pair relaxations, performs TLS GD-to-LE/GD-to-IE/IE-to-LE relaxations when `RelExpr` permits, and otherwise calls `relocate()`.

PLT generation writes fixed instruction templates, then applies no-symbol relocations to fill page and low-offset fields. `AArch64BtiPac` prefixes entries with BTI only when the PLT entry can be an indirect target and emits PAC authentication either as hint-space `autia1716` plus `br` or as `braa`.

`applyBranchToBranchOpt()` supplies AArch64-specific helpers to the generic branch-to-branch optimizer. The helpers identify branch-like relocations, find target-side `R_AARCH64_JUMP26` relocations, and redirect control transfers while respecting `PLT32` addend semantics.

`createTaggedSymbols()` first consumes static memtag metadata sections, then demotes symbols that are not tagged consistently by all object-file declarations and definitions. It rejects dynamic-addend writing when tagged globals remain.

## Dependencies
The file depends on lld ELF `TargetInfo`, relocation scanning (`RelocScan`), `InputSection`, `OutputSection`, `SyntheticSection`, symbol flags, linker arguments, and target implementation helpers. It uses LLVM ELF constants, endian accessors, `DenseMap`, optional values, and generic utilities such as `is_contained`.

It depends on ABI-level AArch64 encodings for ADR/ADRP, MOVW, load/store low-12 relocations, branch immediates, TLSDESC sequences, BTI/PAC instructions, and MTE metadata sections.

## Integration Points
- `setAArch64TargetInfo()` installs the target object in `ctx.target`.
- Dynamic relocation choices integrate with `.rela.dyn`, `.got`, `.got.plt`, `.plt`, `.iplt`, TLSDESC, and authenticated relocation handling.
- `needsThunk()`, `getThunkSectionSpacing()`, and `inBranchRange()` integrate with lld thunk creation for out-of-range calls and jumps.
- `relocate()` contains special `R_AARCH64_JUMP26` behavior used by `AArch64ErrataFix.cpp` to overwrite an instruction with a branch.
- BTI landing-pad validation and BTI/PAC PLT generation interact with GNU property feature bits and PAuth ABI metadata.
- Memtag processing consumes and kills `SHT_AARCH64_MEMTAG_GLOBALS_STATIC` sections before normal output.

## Risks
- Relocation encoding is bit-field heavy; wrong masks or shift sizes can silently corrupt instructions.
- Relaxation logic depends on adjacent relocations and exact instruction forms. Reordering relocations or adding new GOT forms can disable or misapply relaxations.
- Authenticated GOT/TLSDESC flags must remain mutually consistent; mixing auth and non-auth accesses is a security and ABI risk.
- BTI/PAC PLT decisions are conservative but security-sensitive. Missing a case where a PLT address escapes can create invalid indirect branch targets.
- Tagged-symbol consistency rules can demote symbols. Incorrect reference counting could either preserve unsafe tags or strip useful tagging.

## Test/Build Signals
- Tests should cover relocation scan classification, REL addend extraction, relocation encoding for data and instruction relocations, PLT templates, range-thunk decisions, ADRP relaxations, TLS relaxations, branch-to-branch optimization, BTI/PAC PLT output, and MTE tagged-global metadata.
- Cross-endian build coverage matters because `scanSection()` supports both `ELF64LE` and `ELF64BE` while many instruction encoders use little-endian instruction layouts.
- Build signals are successful lld ELF compilation and architecture-specific link tests that inspect dynamic relocations, disassembly, GOT/PLT contents, and diagnostics.
