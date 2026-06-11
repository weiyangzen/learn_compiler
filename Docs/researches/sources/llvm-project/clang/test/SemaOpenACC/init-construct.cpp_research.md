# Research: sources/llvm-project/clang/test/SemaOpenACC/init-construct.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/init-construct.cpp`
- Purpose: Sema rules for `init` clause typing, uniqueness, and device-type arity.
- Key symbols/config: Positive cases cover all clause combinations; negatives cover non-bool `if`, non-integer or ambiguously convertible `device_num`, explicit-only conversions, multiple `device_num`/`if`, and multi-architecture `device_type` on `init`. Template `TestInst<T>` repeats the checks through dependent static members in `HasStuff`.
- Integration/risk/study notes: This file defines the conversion policy for `init`: contextual bool for `if`, implicit integral conversion for `device_num`, and only one architecture in `device_type`. Instantiation notes ensure failures are attributable during template substitution.
