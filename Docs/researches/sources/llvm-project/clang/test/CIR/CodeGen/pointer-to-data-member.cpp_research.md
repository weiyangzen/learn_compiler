# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member.cpp`
Purpose: covers end-to-end representation and use of data-member pointers: globals, returns, runtime access (`pt.*member`, `pt->*member`), incomplete types, and null values. Important symbols are `Point`, `Incomplete`, globals like `ptr_none`/`pt_member`, `cir.get_runtime_member` before lowering, and post-lowering byte-pointer arithmetic via `cir.ptr_stride`. Integration role: this is the broad baseline for data-member pointer ABI lowering and usage, with CIR/LLVM/OGCG alignment. Risks/study notes: null is encoded as `-1`, runtime access depends on byte-offset computation, and incomplete-type cases prove the representation must work without full layout.
