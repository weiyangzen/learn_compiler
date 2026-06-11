# Research: sources/llvm-project/llvm/lib/MC/MCELFObjectTargetWriter.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCELFObjectTargetWriter.cpp`
This is a tiny target-writer base implementation for ELF object writers. The constructor records target ELF header properties (`OSABI`, `ABIVersion`, `EMachine`, `HasRelocationAddend`, `Is64Bit`), while `sortRelocs()` is an empty default hook for target-specific relocation ordering. Integration-wise this class feeds `ELFObjectWriter`; the study point is that relocation sort policy is intentionally deferred to target subclasses.
