# Research: sources/llvm-project/llvm/include/llvm/Support/CSKYAttributes.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CSKYAttributes.h`
Defines CSKY ELF attribute tag numbers and enumerated value spaces for ISA flags, extensions, DSP/VDSP/FPU versions, ABI modes, and hard-FP capabilities, plus `getCSKYAttributeTags()`. It parallels the ARM attribute header as ABI-stable numeric metadata consumed by parsers and emitters. Risks are bitmask interpretation correctness and keeping parser display logic synchronized with these numeric definitions.
