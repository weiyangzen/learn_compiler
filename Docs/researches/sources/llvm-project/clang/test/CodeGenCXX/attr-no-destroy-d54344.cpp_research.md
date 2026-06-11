# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-no-destroy-d54344.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-no-destroy-d54344.cpp`
- Purpose: regression test for a crash/incorrect-code path when `no_destroy` suppresses destructor registration for a global of a class with inherited non-trivial members.
- Important symbols/config: global `e g;` optionally has `__attribute__((no_destroy))`; runs compare normal behavior versus attribute and `-fc++-static-destructors=none/thread-local`. The key signal is presence/absence of `@__cxa_atexit`.
- Dependencies/integration: static initialization/destruction machinery, global ctor emission, and suppression flags.
- Risks: test is intentionally narrow and mostly asserts registration behavior, not full semantic correctness. Important study point: `no_destroy` should prevent teardown without breaking ctor emission.
