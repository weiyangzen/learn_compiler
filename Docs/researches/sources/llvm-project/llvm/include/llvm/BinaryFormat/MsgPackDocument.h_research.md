# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackDocument.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackDocument.h`
- Purpose: declares a mutable in-memory MsgPack DOM (`Document`, `DocNode`, `MapDocNode`, `ArrayDocNode`) optimized as a lighter alternative to older MsgPack types.
- Key symbols: `DocNode` stores a tagged union plus owning `Document` through `KindAndDocument`; `Document` owns backing `Maps`, `Arrays`, and copied `Strings`; YAML/blob conversion and merge-aware `readFromBlob` are ABI functions.
- Integration/risk/study: depends on `MsgPackReader.h` for `Type`; many APIs assert on kind/document ownership, strings/binary can alias external storage unless `Copy`/`fromString` is used, arrays/maps leak unused backing storage until document destruction, and `operator<` forbids map/array keys by assertion.
