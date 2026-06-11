# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-flag.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-flag.cpp`
Compiler-option plumbing test for safe-buffer suggestions through `-cc1`, driver flags, `-fno-safe-buffer-usage-suggestions`, and `-Xclang`, with “last flag wins” precedence checks. `foo` is just a stable unsafe function body used under `verify=ON/OFF`. Integration role is flag semantics, not analysis behavior.
