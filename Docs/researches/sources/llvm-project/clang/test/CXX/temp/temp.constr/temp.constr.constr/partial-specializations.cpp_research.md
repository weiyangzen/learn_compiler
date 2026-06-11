# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/partial-specializations.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/partial-specializations.cpp`
- Purpose: constrained partial-specialization matching for class and variable templates, including invalid atomic constraints and duplicate specialization forms.
- Key symbols: `class_templates::is_same`, `B<T*>` / `B<T**>`, `same_as`, and analogous variable-template namespace. Integration role is constraint satisfaction during partial ordering and specialization selection; risk/study: this mixes true specialization ordering with hard errors from malformed constraint expressions.
