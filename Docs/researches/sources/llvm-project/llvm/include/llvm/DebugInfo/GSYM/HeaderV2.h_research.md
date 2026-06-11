# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/HeaderV2.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/HeaderV2.h`
Declares the V2 header, which shrinks the fixed header and moves layout details into `GlobalData` entries. Important fields are magic/version, address-offset size, `StringTableEncoding`, base address, and number of addresses; key methods parallel V1 with `checkForError`, `decode`, and `encode`. Dependencies are `Header` constants, `FileWriter`, `GsymDataExtractor`, and `Error`. Risks/study notes: V2 raises string/address-info offset widths and adds string-table encoding extensibility, so version negotiation and section discovery start here.
