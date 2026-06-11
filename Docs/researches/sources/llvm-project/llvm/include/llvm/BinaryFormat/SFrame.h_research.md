# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrame.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrame.h`
- Purpose: declares LLVM’s SFrame binary layout support for versioned unwinding metadata, using endian-aware packed structs that mirror on-disk format.
- Key symbols: enums `Version`, `Flags`, `ABI`, `FREType`, `FDEType`, `AArch64PAuthKey`, `FREOffset`, `BaseReg`; templated packed structs `Preamble`, `Header`, `FDEInfo`, `FuncDescEntry`, `FREInfo`, `FrameRowEntry*`; enum table accessors return `ArrayRef<EnumEntry<...>>`.
- Integration/risk/study: depends on `SFrameConstants.def` and LLVM packed-endian utilities; bitfield helpers encode/decode ABI-visible wire bits manually, so spec drift or wrong masks would silently corrupt data; file comment says support targets SFRAME v2 even though `V1` constants remain defined.
