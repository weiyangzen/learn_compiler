# Research: sources/llvm-project/lld/ELF/Arch/MipsArchTree.cpp

## Purpose

This file implements MIPS ELF flag compatibility and synthesis logic for lld. It validates input ABI, NaN, floating-point, PIC, microMIPS, and ISA compatibility, computes output `e_flags`, selects compatible MIPS architecture flags through an architecture tree, and exposes helpers for floating-point ABI merging and MIPS ABI mode queries.

## Important APIs/Data Structures

- `ArchTreeEdge` models child-to-parent compatibility edges among MIPS ISA and machine-extension flags.
- `FileFlags` pairs an `InputFile *` with its ELF `e_flags`.
- `archTree[]` encodes compatible ISA inheritance relationships.
- `calcMipsEFlags<ELFT>(Ctx &)` is the main exported e_flags computation.
- `getMipsFpAbiFlag(Ctx &, InputFile *, uint8_t oldFlag, uint8_t newFlag)` merges `.MIPS.abiflags` FP ABI values and reports incompatibilities.
- `isMipsN32Abi(Ctx &, const InputFile &)`, `isMicroMips(Ctx &)`, and `isMipsR6(Ctx &)` expose ABI/ISA predicates.

## Control Flow

`calcMipsEFlags` collects each object file's ELF header flags. If there are no objects, it derives minimal ABI flags from emulation and N32 settings. Otherwise it calls `checkFlags`, then combines `getMiscFlags`, `getPicFlags`, and `getArchFlags`.

`checkFlags` enforces ABI, NaN mode, FP32/FP64 mode, and unsupported microMIPS 64-bit constraints against the first file's flags.

`getPicFlags` warns about mixing abicalls and non-abicalls code, then computes only PIC/CPIC flags common to all files, adding CPIC when PIC is retained.

`getArchFlags` walks the architecture compatibility tree. It retains the highest compatible ISA/machine flag and reports an error when neither input architecture can reach the other through the parent chain.

FP ABI merging uses `compareMipsFpAbi` to decide whether a new ABI is compatible, stronger, weaker, or invalid relative to the current target FP ABI.

## Dependencies

The file depends on lld `InputFiles.h`, `SymbolTable.h`, and `Target.h`, LLVM ELF constants, and `llvm/Support/MipsABIFlags.h`. It uses `ObjFile<ELFT>` and `ELFFileBase` to read input ELF headers.

## Integration Points

- `Mips.cpp` calls `calcMipsEFlags<ELFT>()` from `MIPS<ELFT>::calcEFlags`.
- `AbiFlagsSection` in `Mips.cpp` calls `getMipsFpAbiFlag` while merging `.MIPS.abiflags`.
- `Mips.cpp` PLT generation and relocation logic query `isMicroMips` and `isMipsR6`.
- `isMipsN32Abi` is an exported helper for determining N32 mode from an input file's flags.

## Risks

- The architecture tree is a hand-maintained compatibility model; missing edges can reject valid combinations or accept invalid ones.
- Compatibility is checked relative to the first file for ABI, NaN, and FP mode, so diagnostics name that file as the target reference.
- PIC compatibility issues are warnings rather than fatal errors, which matches existing behavior but can lead to linked outputs with mixed code models.
- FP ABI compatibility has special cases for `ANY`, `XX`, and `64A`; subtle ordering changes can alter accepted link combinations.

## Test/Build Signals

Tests should cover incompatible ABI names, NaN mode mismatch, FP32/FP64 mismatch, microMIPS 64-bit rejection, PIC/non-PIC warnings, architecture promotion along `archTree`, incompatible ISA diagnostics, empty-input emulation behavior, FP ABI merge diagnostics, and N32/microMIPS/R6 helper results.

Build coverage requires all four explicit `calcMipsEFlags` template instantiations to compile and link with `Mips.cpp`.
