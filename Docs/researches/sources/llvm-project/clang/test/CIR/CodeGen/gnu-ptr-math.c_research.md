# Research: sources/llvm-project/clang/test/CIR/CodeGen/gnu-ptr-math.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/gnu-ptr-math.c`
- Purpose: tests GNU pointer arithmetic on `void*` and function pointers, including add/sub/inc/dec forms.
- Important symbols: typedefs `vptr`, `fptr`; functions `vptr_add/sub/inc/dec` and `fptr_add/sub/inc/dec`.
- Dependencies/integration: CIR uses `cir.ptr_stride` even for `void*` and function pointers; LLVM lowers to byte-based GEP on `i8`.
- Risks/study notes: these are GNU extensions, not portable C. Postfix/prefix increment cases are specifically checked for whether the updated or original value is stored/returned.
