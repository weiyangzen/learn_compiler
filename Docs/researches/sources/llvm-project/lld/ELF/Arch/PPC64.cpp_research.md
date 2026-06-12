# Research: sources/llvm-project/lld/ELF/Arch/PPC64.cpp

## Purpose

This file implements lld's 64-bit PowerPC ELFv2 target backend. It covers target setup, ABI flag validation, TOC base handling, PLT/GOT emission, save/restore helper synthesis, relocation scanning and application, TLS relaxation, TOC and PC-relative GOT optimizations, branch thunk decisions, Power10 prefixed-instruction rewriting, and split-stack prologue adjustment.

## Important APIs/Data Structures

- `PPC64 final : TargetInfo` is the target implementation installed by `setPPC64TargetInfo`.
- `getPPC64TocBase(Ctx &)` returns `.got + 0x8000`, the ABI TOC base.
- `getPPC64GlobalEntryToLocalEntryOffset(Ctx &, uint8_t stOther)` decodes function entry-point offset bits.
- `addPPC64SaveRestore(Ctx &)` synthesizes `_savegpr*` and `_restgpr*` helper sections.
- `PPC64::scanSectionImpl<ELFT, RelTy>()` classifies relocations, TLS sequences, TOC references, and PC-relative optimization hints.
- `PPC64::relocate()` writes ordinary relocations and dispatches TLS relaxation.
- `PPC64::relocateAlloc()` performs final allocation-section optimizations such as PC-relative GOT relaxation and TOC indirection relaxation.
- Instruction enums and `PPCInsns.def` support legacy load/store to prefixed PC-relative load/store conversion.

## Control Flow

Construction sets PPC64 dynamic relocation types, GOT/PLT header sizes, thunk enablement, TLS relocation types, stack-split behavior, page/image defaults, and trap instruction.

`calcEFlags()` enforces ELFv2 by rejecting ABI version 1 and unknown values greater than 2, then returns version 2.

`scanSection()` dispatches to ELF64 little- or big-endian scanning and sorts `.toc` relocations by offset. `scanSectionImpl` classifies absolute, PC-relative, GOT, TOC-relative, PLT, and TLS relocations. It detects old compiler TLS sequences lacking GD/LD markers and disables some relaxation in that section. It also records non-relaxable `.toc` entries for safer TOC optimization.

`relocate()` first checks whether a TLS relocation should be transformed from GD/LD/IE to IE/LE. If not, it applies the requested relocation field: 16-bit high/low/ha variants, DS/DQ alignment-sensitive fields, 32/64-bit values, branch immediates, and 34-bit prefixed PC-relative forms.

`relocateAlloc()` applies higher-level optimizations after target VAs are known. It relaxes eligible `R_PPC64_GOT_PCREL34` and paired `R_PPC64_PCREL_OPT`, converts eligible TOC-indirect loads into direct TOC-relative address materialization, patches TOC restore nops after calls, then falls through to `relocate`.

PLT generation writes an ELFv2 resolver stub, one-branch PLT entries back to the resolver, and IPLT call stubs that load and branch through TOC-relative GOT PLT slots.

## Dependencies

The file depends on lld `InputFiles.h`, `OutputSections.h`, `RelocScan.h`, `SymbolTable.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, and `Thunks.h`. It uses LLVM ELF constants, endian helpers, object-file accessors, and integer range utilities.

`PPCInsns.def` is included through a `PCREL_OPT` macro in three places to validate legacy instructions, map them to prefixed forms, and choose operand masks.

## Integration Points

- `setPPC64TargetInfo(Ctx &)` installs the backend.
- `initTargetSpecificSections()` creates `PPC64LongBranchTargetSection` for thunk support.
- `getPPCDFormOp` and `getPPCDSFormOp` are exported helpers used by PPC TLS relaxation code.
- `addPPC64SaveRestore` provides linker-defined helper functions expected by GCC-generated code.
- Thunk hooks account for PLT calls, TOC-clobbering callees, NOTOC calls, local-entry offsets, and branch range.
- Split-stack support uses `adjustPrologueForCrossSplitStack` to patch function prologues.

## Risks

- TOC optimization is intentionally conservative but still depends on matching `.toc` section symbols, relocation addends, and `.rela.toc` contents.
- PC-relative optimization depends on exact instruction encodings and `PPCInsns.def` coverage; unrecognized access instructions currently produce an error in the relaxation path.
- TLS GD/LD marker detection disables relaxation for old compiler patterns, trading optimization for correctness.
- Half16 big-endian handling, DS/DQ alignment masks, and prefixed-instruction byte ordering are subtle.
- Thunk decisions depend on `st_other` local-entry bits and TOC-clobber semantics; mistakes can break inter-procedure TOC state.
- Split-stack prologue patching pattern-matches raw instructions and only succeeds for expected compiler output.

## Test/Build Signals

Tests should cover ELFv2 e_flags validation, TOC base GOT header, PLT/IPLT output, save/restore helper synthesis, little- and big-endian half16 relocation writes, DS/DQ alignment checks, TOC optimization success/failure, Power10 PC-relative GOT relaxation and `R_PPC64_PCREL_OPT`, TLS GD/LD/IE to IE/LE transformations in TOC and PC-relative forms, thunk decisions for PLT/NOTOC/st_other/range cases, TOC restore nop patching, and split-stack prologue adjustment.

Build confidence depends on compiling both endian variants and macro-expanding `PPCInsns.def` consistently in all three include sites.
