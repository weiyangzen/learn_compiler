# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-deviceptr-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-deviceptr-clause.c`
- Purpose: Sema validation for pointer-only `deviceptr`.
- Key symbols/config: Rejects scalars, arrays, array elements, sub-arrays, structs, and non-pointer members; accepts `PtrArray[0]` and `s.PtrMem`. Also rejects `deviceptr` on `enter data`, `exit data`, and `host_data`.
- Integration/risk/study notes: This is the data-construct analogue of the detach rules, but for `data`. The distinction between pointer variables and arrays-of-pointer objects is a key study point.
