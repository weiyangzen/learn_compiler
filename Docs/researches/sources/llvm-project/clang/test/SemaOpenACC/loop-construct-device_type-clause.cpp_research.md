# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-clause.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-clause.cpp`
- Purpose: C++-specific parsing/diagnostic coverage for loop `device_type` with dependent expressions.
- Key symbols/config: Template `TemplUses<T>` exercises valid simple architectures and an invalid dependent `device_type(T::value)` expecting parse errors (`expected ','`, `expected identifier`); one line uses `#pragma acc kernels ... for(...)`, likely to ensure a non-loop directive in the same file does not interfere with parsing expectations.
- Integration/risk/study notes: The main point is that `device_type` accepts identifiers, not arbitrary dependent expressions. This complements the C test by proving the parser rejects C++-dependent syntax at token level rather than later semantic validation.
