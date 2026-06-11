# Research: sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeCommon.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeCommon.h`
- Purpose: shared serialization bitfield layout for alloca instruction packed flags used by both bitcode reader and writer.
- Key symbols: `AllocaPackedValues` with `Bitfield::Element` slices `AlignLower`, `UsedWithInAlloca`, `ExplicitType`, `SwiftError`, `AlignUpper`.
- Integration/risk/study: preserves backward compatibility by splitting alignment across lower and upper bits; any writer/reader mismatch here changes on-disk interpretation.
