# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-callback.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-callback.cpp`
Baseline MSan destructor instrumentation test: D1 delegates to D2, defaulted trivial destructors may disappear, and non-trivial/defaulted cases still emit poisoning once in the real destructor. It is the simplest reference for where `__sanitizer_dtor_callback_fields` should appear.
