# Research: sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeWriterPass.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeWriterPass.h`
- Purpose: pass-manager adapters for emitting IR as bitcode in both legacy and new pass managers.
- Key symbols: `createBitcodeWriterPass`, `isBitcodeWriterPass`, and `BitcodeWriterPass` with knobs for use-list preservation, summary emission, and module hash emission.
- Integration/risk/study: thin wrapper over bitcode writer functionality; pass users must choose the correct API for legacy vs new PM.
