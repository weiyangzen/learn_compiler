# Research: sources/llvm-project/llvm/include/llvm/Support/VirtualOutputConfig.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/VirtualOutputConfig.h`
Purpose: bitfield configuration object for virtual outputs. Important symbols are `vfs::OutputConfig`, generated getters/setters from the `.def` file, convenience methods `setBinary`, `setTextWithCRLF`, `setOpenFlags`, equality operators, and stream/debug printing. Dependencies include `VirtualOutputConfig.def`, `raw_ostream`, and `sys::fs::OpenFlags`. Integration role: normalized policy carrier passed from tools/backends to output-file creation. Risks/study notes: it is fully boolean/bitfield-based, so incompatible combinations are possible until validated by backends; `setOpenFlags` has special logic to reject CRLF without Text.
