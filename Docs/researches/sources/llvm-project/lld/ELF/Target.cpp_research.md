# Research: sources/llvm-project/lld/ELF/Target.cpp

## Purpose

`Target.cpp` provides the common, architecture-independent implementation behind `TargetInfo`. It selects the active target backend from the ELF machine type, formats relocation names for diagnostics, maps output-buffer locations back to input sections for error reporting, and implements default target hooks for addends, thunks, TLS/GOT expressions, branch range, split-stack handling, relocation application over allocated sections, and image-base selection.

## Important APIs/data structures

`toStr(Ctx &, RelType)` converts relocation type numbers into target-specific names using the ELF machine from `ctx.arg.emachine`. `operator<<(const ELFSyncStream &, RelType)` routes relocation names into LLD diagnostics. `setTarget(Ctx &)` dispatches to the architecture setup functions declared in `Target.h`, such as `setAArch64TargetInfo`, `setARMTargetInfo`, `setMipsTargetInfo`, `setPPC64TargetInfo`, `setRISCVTargetInfo`, and `setX86_64TargetInfo`.

`getErrorPlace(Ctx &, const uint8_t *loc)` returns an `ErrorPlace` containing the owning input section, object-location text, and optional source-location text for a byte location. `TargetInfo` default methods provide fallback behavior for `getImplicitAddend`, `usesOnlyLowPageBits`, `needsThunk`, `adjustPrologueForCrossSplitStack`, `inBranchRange`, `adjustTlsExpr`, `adjustGotPcExpr`, `relocateAlloc`, `relocateEh`, and `getImageBase`.

The local helper `relocateImpl` is the shared relocation loop for normal allocated input sections and EH input sections.

## Control flow

Target setup begins with `setTarget`, which switches on `ctx.arg.emachine`; unsupported machine values are fatal. During diagnostics, `toStr` asks LLVM for the relocation name and falls back to `Unknown (<type>)`.

When a relocation error needs location text, `getErrorPlace` scans `ctx.inputSections`, skips non-regular, parentless, and NOBITS sections, computes each section's bytes either from the output buffer or decompressed input contents, and checks whether `loc` lies in that byte range. If it matches, the function builds object and source location strings from the input section.

For output relocation, `relocateAlloc` and `relocateEh` compute the section output address and call `relocateImpl`. `relocateImpl` iterates `sec.relocs()`, computes the relocation target VA with `InputSectionBase::getRelocTargetVA`, sign-extends the value to the output word size, skips `R_RELAX_HINT`, and delegates actual encoding to the virtual `TargetInfo::relocate`.

`getImageBase` prefers `--image-base`, otherwise returns zero for position-independent output and `defaultImageBase` for non-PIE executables.

## Dependencies

The file includes `Target.h`, `InputFiles.h`, `OutputSections.h`, `RelocScan.h`, `SymbolTable.h`, and `Symbols.h`. It uses LLVM object ELF constants and relocation name helpers, LLD diagnostics (`Fatal`, `Err`, `InternalErr`, `ELFSyncStream`), `InputSection`/`EhInputSection` relocation APIs, and `Ctx` configuration/output-buffer state.

## Integration points

Architecture implementation files provide the `set*TargetInfo` functions selected here and override the virtual hooks whose defaults are defined here. `Writer.cpp` and relocation-scanning code consume `ctx.target` after `setTarget`. `TargetInfo::relocateAlloc` is used when output sections write relocated input contents. `getErrorPlace` is integrated with range/alignment diagnostics in `Target.h` inline helpers and target-specific relocation code.

## Risks

A missing or wrong `setTarget` case makes a whole architecture unsupported or misconfigured. `getErrorPlace` depends on address-to-buffer mapping being valid; before `ctx.bufferStart` exists it falls back to decompressed input data, so synthetic sections without data must be handled carefully. The default hooks are intentionally conservative but can mask missing target overrides until an unsupported relocation mode is encountered. `relocateImpl` assumes relocation offsets are valid for the section buffer and that `getRelocTargetVA` returns a value appropriate for the target's `relocate` implementation.

## Test/build signals

Build signals include successful compilation of all explicit target setup references. Runtime test signals include LLD ELF tests for unsupported `e_machine` diagnostics, relocation-name diagnostics, range/alignment errors with useful file/source locations, relocation application for REL/RELA inputs, `R_RELAX_HINT` skipping, EH-frame relocation, `--image-base`, PIE image-base zeroing, and architecture-specific target initialization.
