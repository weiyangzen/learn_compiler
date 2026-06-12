# Research: sources/llvm-project/lld/ELF/AArch64ErrataFix.cpp

## Purpose
This file implements lld's link-time workaround for Arm Cortex-A53 erratum 843419 on AArch64. It scans assigned executable output addresses for a vulnerable instruction sequence, replaces the vulnerable load/store instruction with an immediate branch, and inserts a small `.text.patch` synthetic section that replays the replaced instruction and branches back to the original stream.

The implementation is intentionally address-dependent. It runs after output and input sections have addresses, may insert new sections that perturb later addresses, and returns whether another address assignment pass is needed.

## Important APIs and Data Structures
- `AArch64Err843419Patcher::createFixes()` is the public entry point. It initializes mapping-symbol state, scans executable output sections, inserts patches, and reports whether addresses changed.
- `Patch843419Section` is a synthetic executable input section named `.text.patch`. It stores `patchee`, `patcheeOffset`, and `patchSym`, has size 8, copies the replaced load/store into its first word, and uses a relocation at offset 4 to jump back.
- `sectionMap` is populated by `init()` from section symbols and AArch64 mapping symbols. It maps each executable `InputSection` to its section symbol and sorted `$x`/`$d` map symbols.
- Instruction recognizers such as `isADRP`, `isLoadStoreClass`, `isST1`, `isSTP`, `isLoadStoreRegisterUnsigned`, and `isBranch` are narrow decoders for the erratum pattern rather than a complete AArch64 disassembler.
- `scanCortexA53Errata843419()` advances through only page offsets `0xff8` and `0xffc`, returning the offset of the instruction to patch.
- `implementPatch()` creates a patch section and rewrites or adds a `R_AARCH64_JUMP26` relocation at the patched instruction.

## Control Flow
`createFixes()` lazily calls `init()`, then iterates `ctx.outputSections`. It only considers sections with both `SHF_ALLOC` and `SHF_EXECINSTR`, descends to `InputSectionDescription` commands, calls `patchInputSectionDescription()`, and inserts any returned patches.

`init()` walks local symbols from `ctx.objectFiles`, records section symbols, records executable-section mapping symbols, stable-sorts them by value, removes consecutive duplicate code/data kinds, and drops leading data markers so scanning starts at code.

`patchInputSectionDescription()` skips synthetic sections, ensures each section has a section symbol if none was found, and scans only ranges starting at `$x` up to the next `$d` or end of section. Inside each code range, `scanCortexA53Errata843419()` jumps to candidate offsets, decodes three or four instructions, and tests the required ADRP/load-store/final unsigned-load-store sequence.

When a match is found, `implementPatch()` checks for an existing relocation at the patchee offset. It skips already patched `R_AARCH64_JUMP26` cases and TLS IE-to-LE cases that will no longer form the pattern. Otherwise it creates `Patch843419Section`, moves any load/store relocation into the patch at offset 0, and redirects the original site to branch to `patchSym`.

`insertPatches()` places patches at intervals controlled by `ctx.target->getThunkSectionSpacing()`, preferring locations after executable sections while keeping branches in range. It merges the patch list into `isd.sections` by `outSecOff`, forcing patches before non-patches at equal offsets, and relies on later address reassignment to recompute final offsets.

## Dependencies
This file depends on lld ELF core types (`Ctx`, `InputSection`, `InputSectionDescription`, `OutputSection`, `SectionCommand`, `Defined`, `Symbol`), synthetic section support, relocation helpers, target relocation writers, linker script section descriptions, and LLVM support utilities such as `stable_sort`, `unique`, `find_if`, `utohexstr`, and endian readers/writers.

It also depends on AArch64 relocation semantics from `TargetInfo::relocateAlloc()` and on the special behavior of `R_AARCH64_JUMP26`, which can overwrite a non-branch instruction with a branch opcode.

## Integration Points
- Declared by `AArch64ErrataFix.h` and used by the ELF link pipeline when the Cortex-A53 843419 fix option is enabled.
- Emits local synthetic symbols named `__CortexA53843419_<addr>` and `$x` for patch sections.
- Mutates `InputSection::relocs()` and `InputSectionDescription::sections`, so it integrates tightly with relocation application, thunk-style placement, and subsequent address assignment.
- Reuses mapping-symbol conventions also used by the AArch64 ABI and by other target-specific code to avoid interpreting inline data as instructions.

## Risks
- The decoder is intentionally partial. It must remain aligned with the documented erratum conditions; adding architecture revisions or instruction classes without updating the recognizers could create false negatives.
- Patch insertion changes addresses, and new addresses can expose new vulnerable sequences. The caller must iterate until `createFixes()` returns false.
- Relocation rewriting at the patchee offset is subtle. Incorrectly preserving, moving, or replacing a relocation can break the original load/store semantics or branch target.
- Mapping-symbol quality is important. Missing or malformed `$x`/`$d` symbols can cause data to be scanned as code or code to be skipped.
- Branch-range assumptions depend on `getThunkSectionSpacing()` and output-section placement. Very large executable sections can stress patch reachability.

## Test/Build Signals
- Relevant tests should link AArch64 objects with vulnerable sequences at `0xff8` and `0xffc` page offsets, verify insertion of `.text.patch`, verify branch relocation rewriting, and confirm no patch is emitted for data ranges or TLS IE-to-LE relaxable sequences.
- Regression checks should include repeated fix passes because inserting patches can move later code.
- Build signals are C++ compilation of this file with the rest of lld ELF and target-specific relocation APIs, plus link-time tests that inspect disassembly, relocations, and synthetic symbol names.
