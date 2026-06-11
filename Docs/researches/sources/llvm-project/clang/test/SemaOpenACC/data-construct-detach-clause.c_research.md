# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-detach-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-detach-clause.c`
- Purpose: Sema validation for pointer-only `detach`.
- Key symbols/config: Tests scalars, arrays, pointer arrays, struct members, and sub-arrays against `detach`, expecting “expected pointer” or “sub-array is not allowed here” diagnostics; only `PtrArray[0]` and `s.PtrMem` are accepted. Also rejects the clause on `data`, `enter data`, and `host_data`.
- Integration/risk/study notes: This distinguishes pointer variables from arrays-of-pointers and array elements, which is easy to regress in type-based validation. The note/error pairing documents the intended UX for sub-array misuse.
