# Research: sources/llvm-project/llvm/include/llvm/TableGen/Parser.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/Parser.h`
Minimal parser entry declaration for TableGen source files. The only symbol is `TableGenParseFile(SourceMgr&, RecordKeeper&)`, returning `false` on success and `true` on failure, with an explicit note that current parser invocation relies on global state and is not thread-safe. Integration role is the parse front door for tblgen-based tools; the main risk is exactly that non-thread-safe global parser state.
