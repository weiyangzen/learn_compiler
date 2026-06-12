# Research: sources/llvm-project/lld/ELF/Arch/LoongArch.cpp

## Purpose

This file implements lld's ELF target backend for LoongArch. It configures target metadata, dynamic relocation kinds, GOT/PLT layout, ELF flag validation, relocation scanning, relocation application, TLS transformations, GOT-to-PC-relative optimizations, and linker relaxation for LoongArch executable code.

The backend supports both 32-bit and 64-bit little-endian LoongArch modes through `ctx.arg.is64`, with larger 64-bit relocation families handled where needed.

## Important APIs/Data Structures

- `LoongArch final : TargetInfo` is the target entry point installed by `setLoongArchTargetInfo`.
- `LoongArch::calcEFlags()` validates input object ABI flags and rejects unsupported LoongArch object ABI versions.
- `LoongArch::scanSectionImpl<ELFT, RelTy>()` classifies raw ELF relocations into lld `RelExpr` values and creates `Relocation` records.
- `LoongArch::relocate()` writes individual relocation results into instruction/data fields.
- `LoongArch::relocateAlloc()` performs allocation-section relocation with additional TLS and GOT optimizations.
- `LoongArch::relaxOnce()` and `LoongArch::finalizeRelax()` implement iterative code-size relaxation.
- `synthesizeAlign()`, `synthesizeAlignForInput()`, and `finalizeSynthesizeAligns()` synthesize `R_LARCH_ALIGN` relocations during relocatable links.
- Local enums `Op` and `Reg` encode LoongArch instruction opcodes and register numbers used to write PLT and relaxation replacement instructions.
- Helpers such as `getLoongArchPageDelta`, `setJ20`, `setK12`, `setK16`, `setD5k16`, and `handleUleb128` centralize instruction-field and LEB128 patching.

## Control Flow

Construction sets page-size defaults, trap instruction, dynamic relocation types, TLS relocation types, GOT/PLT header sizes, and PLT entry sizes.

Relocation processing starts in `scanSection`, dispatching to `scanSection1` with `ELF64LE` or `ELF32LE`. `scanSectionImpl` loops over raw relocations, reports undefined symbols, reads addends, and classifies cases into absolute, PC-relative, page-PC, GOT, TLS LE/IE/GD/LD, TLSDESC, relaxation-hint, and add/sub relocation handling. Many TLS and PLT paths use `RelocScan` helpers and continue without falling through to generic processing.

`relocate()` is the low-level patcher. It writes data relocations, branch immediates, call pairs, PC-relative page pieces, absolute high/low parts, 64-bit split immediates, LoongArch add/sub relocations, ULEB128 changes, and TLSDESC addends. Range and alignment checks happen before writing branch and immediate fields.

Relaxation is multi-stage. `relax()` detects relaxable relocation patterns, computes dropped bytes, updates symbol anchors, and records replacement relocation types and instruction writes in `RelaxAux`. `relaxOnce()` iterates executable output sections. `finalizeRelax()` rewrites section contents, updates relocation offsets and types, and removes bytes once convergence is reached.

`relocateAlloc()` applies allocation-section relocations after optional transformations: IE-to-LE, TLSDESC-to-IE/LE, GOT-indirection-to-PC-relative conversion, and extreme-code-model fallback to the normal relocation classifier.

## Dependencies

The file depends on lld ELF internals from `InputFiles.h`, `OutputSections.h`, `RelocScan.h`, `Symbols.h`, `SyntheticSections.h`, and `Target.h`. It also uses LLVM ELF constants, endian helpers, LEB128 encoding/decoding, `SmallVector`, `stable_sort`, and integer range utilities.

It relies on shared lld state in `Ctx`, including `ctx.arg`, `ctx.in.got`, `ctx.in.gotPlt`, `ctx.in.plt`, `ctx.outputSections`, symbol flags such as `NEEDS_TLSGD` and `NEEDS_TLSDESC`, and relaxation storage attached to input sections.

## Integration Points

- `setLoongArchTargetInfo(Ctx &)` installs the backend into `ctx.target`.
- `getLoongArchPageDelta()` is exported in namespace `lld::elf` for other LoongArch-aware code paths.
- GOT/PLT methods are called by synthetic section and writer code when laying out dynamic linking structures.
- `scanSectionImpl` feeds lld's generic relocation pipeline with architecture-specific `RelExpr` choices.
- Relaxation hooks integrate with the generic address-assignment loop through `TargetInfo::relaxOnce`, `synthesizeAlign`, `relocateAlloc`, and `finalizeRelax`.

## Risks

- The `R_LARCH_PCALA_HI20` handling intentionally over-approximates PLT need because LO12 relocations do not point back to their HI20 relocations. This can lose precision and relies on later relaxation to recover common cases.
- Relaxation depends on relocation adjacency, `R_LARCH_RELAX` markers, decoded register relationships, and stable relocation ordering.
- Synthesized alignment relocation logic mutates relocation sections and assumes a base section with existing `R_LARCH_RELAX` relocations.
- TLS and TLSDESC optimization has separate normal/medium versus extreme-code-model behavior; wrong `expr` transitions can produce invalid instruction sequences.
- GOT-to-PC-relative conversion leaves GOT entries in place by design, so it optimizes code generation without shrinking all dynamic data side effects.
- Instruction field writers use manual bit masks; errors can silently corrupt machine code.

## Test/Build Signals

Relevant tests should exercise LoongArch 32/64-bit links, ABI flag mismatch diagnostics, PLT/GOT output, dynamic relocations, RELA/CREL relocatable links with synthesized alignment, branch range errors, TLS IE/GD/LD/TLSDESC transformations, GOT-to-PC-relative optimization, extreme code model relocations, and multi-pass relaxation convergence.

Build coverage comes from compiling this target backend with lld ELF. Runtime confidence depends on linker tests that inspect relocated instructions and section sizes, because many paths are architecture-specific instruction encoders rather than ordinary C++ behavior.
