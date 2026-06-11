# Research: sources/llvm-project/clang/test/Analysis/Inputs/overloaded-delete-in-header.h

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/overloaded-delete-in-header.h`
Purpose: header input for new/delete analyzer tests involving class-specific `operator delete`.  
Key symbols/deps: `DeleteInHeader::operator delete`, writes before and after `::operator delete(ptr)`; integration role is use-after-free detection across overloaded delete definitions in headers.
