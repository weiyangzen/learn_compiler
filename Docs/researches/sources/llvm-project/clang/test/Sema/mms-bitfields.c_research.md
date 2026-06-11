# Research: sources/llvm-project/clang/test/Sema/mms-bitfields.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mms-bitfields.c`
- Purpose: checks Microsoft bitfield packing behavior and the optional warning `-Wms-bitfield-padding`.
- Key config: `-fms-layout-compatibility=microsoft`, `#pragma pack(push,1)`, size assertions via negative-array trick.
- Integration/risk/study: couples Sema record-layout expectations with ABI warning generation; comments identify the “preceding bit-field” note anchor.
