# Research: sources/llvm-project/clang/test/Sema/pass-object-size.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pass-object-size.c`
- Purpose: validates `pass_object_size` / `pass_dynamic_object_size` attribute syntax, subject restrictions, overload compatibility, and the rule that function addresses cannot be taken when such hidden parameters exist.
- Key symbols: macros `PS`, overloaded `Overloaded*`, `NotOverloaded`, `IsOverloaded`, `TakeFn*`, `mismatch*`.
- Integration/risk/study: critical for fortified libc-style APIs; the “candidate address cannot be taken” notes are the central integration behavior.
