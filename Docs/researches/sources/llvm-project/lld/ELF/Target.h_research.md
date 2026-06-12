# Research: sources/llvm-project/lld/ELF/Target.h

## Purpose

`Target.h` declares LLD ELF's target abstraction. `TargetInfo` centralizes architecture-specific policy and byte encoding for relocations, GOT/PLT entries, thunk decisions, relaxation, split-stack adjustment, branch range checks, target-specific synthetic sections, trap/NOP instruction data, and ABI constants. The header also declares architecture helper APIs used across ELF linking.

## Important APIs/data structures

`TargetInfo` is the key class. Required target overrides include `getRelExpr(RelType, const Symbol &, const uint8_t *)` and `relocate(uint8_t *, const Relocation &, uint64_t)`. Optional hooks include `calcEFlags`, `initTargetSpecificSections`, `getDynRel`, GOT/PLT writers, `getImplicitAddend`, PLT symbol creation, low-page-bit checks, `needsThunk`, thunk spacing, split-stack prologue patching, branch range checks, relocation scanning, `finalizeRelocScan`, allocation/EH relocation, relaxation passes, jump-instruction optimization, and TLS/GOT expression adjustment.

Important target ABI fields include relocation type IDs (`copyRel`, `gotRel`, `pltRel`, `relativeRel`, `iRelativeRel`, TLS relocations), entry sizes (`gotEntrySize`, `pltEntrySize`, `pltHeaderSize`, `ipltEntrySize`), GOT header counts, PPC64 dynamic-section flags, `needsThunks`, `trapInstr`, optional `nopInstrs`, and `needsMoreStackNonSplit`.

The header also declares `ErrorPlace`, `getErrorPlace`, `getErrorLoc`, `setTarget`, architecture initialization functions, MIPS/PPC/AArch64/ARM/RISC-V/Hexagon helpers, range-checking inline functions, endian-aware `read16/read32/read64` and `write16/write32/write64`, and the `invokeELFT` template-dispatch macro.

## Control flow

The linker initializes `ctx.target` through `setTarget`, then shared code calls virtual hooks throughout relocation scanning, synthetic-section construction, address assignment, relaxation, thunk creation, and writing. Relocation scanning starts from `scanSection`, can use templated default implementations, and may be followed by target-specific `finalizeRelocScan`. During section writing, `relocateAlloc` and `relocateEh` process stored relocations and call `relocate`.

Thunks are controlled by `needsThunk`, `getThunkSectionSpacing`, `inBranchRange`, and the architecture values set by the selected backend. Relaxation is iterative through `relaxOnce`, optional alignment synthesis, and `finalizeRelax`. Diagnostics use `checkInt`, `checkUInt`, `checkIntUInt`, and `checkAlignment`, which report through `reportRangeError` or `Err` with `getErrorLoc`.

## Dependencies

The header depends on `Config.h`, `InputSection.h`, LLD error handling, LLVM ELF object types, string utilities, compiler annotations, and math helpers. It forward-declares `Defined`, `InputFile`, `Symbol`, and `Relocs`. The declared helper APIs integrate with architecture files, synthetic sections, symbol handling, and relocation scanning.

## Integration points

`Target.cpp` implements the common defaults and target selection. Architecture-specific files set concrete `TargetInfo` subclasses. `Thunks.cpp` uses target state and endian writers for thunk byte generation. `Writer.cpp` uses image-base defaults, thunk/relaxation hooks, trap instructions, NOP data, execute-only checks, and final relaxation. `SyntheticSections.h` classes use GOT/PLT writer hooks and relocation IDs. Inline range/alignment helpers provide consistent diagnostics for all relocation encoders.

## Risks

The target abstraction is a high-blast-radius contract: incorrect relocation IDs, entry sizes, branch ranges, or GOT/PLT encodings can produce silently invalid binaries. Defaults such as `inBranchRange == true`, `needsThunk == false`, and zero dynamic relocation IDs are safe only if the target explicitly overrides every required feature. `invokeELFT` depends on `ctx.arg.ekind` being valid. Endian-aware helpers must be used consistently; raw stores would break big-endian targets. Range-check diagnostics require correct `loc` pointers to map errors back to input.

## Test/build signals

Build signals include successful instantiation across ELF32/ELF64 and little/big endian target builds. Behavioral tests should cover target selection for each supported `EM_*`, relocation expression classification, relocation encoding and range diagnostics, GOT/PLT output, TLS relaxation, thunk insertion, target relaxation convergence, split-stack adjustments, PPC64 TOC behavior, MIPS ABI helpers, AArch64 page/BTI helpers, RISC-V relaxation finalization, and endian-correct reads/writes.
