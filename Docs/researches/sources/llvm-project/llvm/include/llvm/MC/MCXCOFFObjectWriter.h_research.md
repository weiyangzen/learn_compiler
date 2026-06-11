# Research: sources/llvm-project/llvm/include/llvm/MC/MCXCOFFObjectWriter.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCXCOFFObjectWriter.h`
XCOFF target writer exposes format tag, `is64Bit`, and target relocation classification as `(type, sign/size)` pairs; abstract `XCOFFObjectWriter` adds AIX CPU type and hooks for exception-table and embedded-metadata entries. Its role is final XCOFF-specific serialization, with relocation encoding split from higher-level streamer logic.
