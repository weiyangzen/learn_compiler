# Research: sources/llvm-project/lld/ELF/Arch/PPC.cpp

## Purpose

This file implements lld's 32-bit PowerPC ELF target backend. It configures PPC32 dynamic relocation types, Secure PLT and `.glink` generation, GOT header and GOT PLT entries, relocation scanning, relocation application, branch thunk decisions, TLS relaxation, and `.got2` handling for PIC call stubs.

## Important APIs/Data Structures

- `PPC final : TargetInfo` is installed by `setPPCTargetInfo`.
- `Got2Section : SyntheticSection` is an empty synthetic section used to collect `.got2` input sections and compute per-file GOT2 offsets.
- `writePPC32GlinkSection(Ctx &, uint8_t *, size_t)` writes canonical PLT entries and the lazy resolver stub in `.glink`.
- `PPC::scanSectionImpl<ELFT, RelTy>()` classifies PPC32 relocations and TLS patterns.
- `PPC::relocate()` writes relocation results and dispatches TLS relaxations.
- `relaxTlsGdToIe`, `relaxTlsGdToLe`, `relaxTlsLdToLe`, and `relaxTlsIeToLe` rewrite instruction sequences.

## Control Flow

The constructor sets PPC32 relocation constants, GOT/PLT sizes, thunk enablement, TLS relocation types, page/image defaults, and the trap instruction.

`initTargetSpecificSections()` creates `ctx.in.ppc32Got2` and adds it to input sections. `Got2Section::finalizeContents()` later records each `.got2` input section on its owning file for call-stub generation.

`writePPC32GlinkSection()` emits optional canonical PLT stubs for non-PIE, then writes per-entry branch veneers followed by a PIC or non-PIC `PLTresolve` sequence. `writeGotPlt()` points GOT PLT entries at the corresponding `.glink` resolver branch.

`scanSection()` chooses little- or big-endian ELF32 dispatch. `scanSectionImpl` classifies absolute, PC-relative, GOT, PLT, and TLS relocations. PLTREL24 handles ifunc, preemptible, and direct-call cases differently, and TLS marker relocations can skip the following `REL24`.

`relocate()` applies 16-bit high/low/ha, 32-bit, 14-bit branch, and 24-bit branch relocations. TLS relocation cases dispatch to relaxation helpers when `rel.expr` indicates LE or IE conversion.

## Dependencies

The file depends on lld `InputFiles.h`, `OutputSections.h`, `RelocScan.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, and `Thunks.h`. It uses LLVM endian helpers and ELF relocation constants. Shared helpers include `writePPC32PltCallStub`, `getPPCDFormOp`, and `getPPCDSFormOp`.

## Integration Points

- `setPPCTargetInfo(Ctx &)` installs the backend.
- `.glink` generation is invoked by PPC32-specific PLT section logic rather than `writePltHeader`/`writePlt`, which intentionally `llvm_unreachable`.
- Thunk logic integrates with lld's generic thunk framework through `needsThunk`, `getThunkSectionSpacing`, and `inBranchRange`.
- `Got2Section` cooperates with PPC32 PLT call stubs by mapping input files to their `.got2` sections.
- TLS relaxations consume `RelocScan` expression decisions and rewrite instructions at final relocation time.

## Risks

- Secure PLT code emission is hand-encoded and differs for PIC and non-PIC links.
- `R_PPC_PLTREL24` uses the `0x8000` addend bit to select call-stub type; direct-call handling masks it out.
- TLS marker relocations skip adjacent relocations; malformed ordering can affect scanner behavior.
- Half16 read/write helpers must account for big-endian pointers landing in the middle of an instruction word.
- `Got2Section` is empty but semantically important; removing it would break per-file `.got2` offset discovery.

## Test/Build Signals

Tests should cover big- and little-endian PPC32 relocation writes, Secure PLT `.glink` layout for PIC/non-PIC and lazy/immediate binding, canonical PLT entries, PLTREL24 ifunc/preemptible/local paths, branch thunk creation and range limits, `.got2` collection, GOT header contents, and GD/LD/IE-to-LE TLS relaxation instruction rewrites.
