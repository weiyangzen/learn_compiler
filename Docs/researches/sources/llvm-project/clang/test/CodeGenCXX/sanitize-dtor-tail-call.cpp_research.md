# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-tail-call.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-tail-call.cpp`
Checks that sanitized destructors carry `"disable-tail-calls"="true"` and still emit an explicit poisoning call before returning. This guards an optimization hazard where tail calls could remove or reorder the sanitizer hook.
