# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrameConstants.def

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/SFrameConstants.def`
- Purpose: X-macro definition source for SFrame versions, flags, ABI tags, FRE/FDE type bits, pointer-auth keys, and FRE offset-size encodings.
- Key content: current version codes `V1`/`V2`, v2 flag bits, AArch64/AMD64 ABI tags, address-width FRE types, PC increment/mask FDE types, A/B pAuth keys, and 1/2/4-byte offset classes.
- Integration/risk/study: consumed by `SFrame.h` for enum declarations and likely stringification tables elsewhere; macro guard requires one handler family to be defined.
