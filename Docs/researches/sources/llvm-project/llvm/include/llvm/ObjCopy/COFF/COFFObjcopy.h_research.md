# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/COFF/COFFObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/COFF/COFFObjcopy.h`
Purpose: declares the COFF backend entry point for objcopy transformations. Important symbols: `coff::executeObjcopyOnBinary(const CommonConfig&, const COFFConfig&, object::COFFObjectFile&, raw_ostream&)`. Dependencies: `Compiler.h`, forward declarations for `Error`, `raw_ostream`, and `COFFObjectFile`. Integration role: format-specific execution function called by generic objcopy dispatch. Risks/study notes: all behavior is implementation-side; this header only establishes the handoff contract.
