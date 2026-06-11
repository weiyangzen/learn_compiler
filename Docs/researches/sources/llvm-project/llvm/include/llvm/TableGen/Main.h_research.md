# Research: sources/llvm-project/llvm/include/llvm/TableGen/Main.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/Main.h`
Common tblgen entry-point declarations. Important symbols are `TableGenOutputFiles`, callback types `TableGenMainFn` and `MultiFileTableGenMainFn`, two `TableGenMain` overloads, and global CLI option `EmitLongStrLiterals`. Integration role is the standard driver contract for tblgen tools, including multifile generation; risk is that output-file naming uses `StringRef` keys over `std::string` storage, so lifetime/ownership must be handled carefully by implementations.
