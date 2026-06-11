# Research: sources/llvm-project/clang/test/Analysis/thread-safety-handle-parenthesis.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/thread-safety-handle-parenthesis.cpp`
Purpose: thread-safety warning regression ensuring parenthesized access to a `guarded_by` field is treated the same as unparenthesized access. `Baz::protected_num_` is guarded by `lock_`, and both `baz.protected_num_` and `(baz.protected_num_)` should warn when read without holding the mutex. Integration role: syntax-normalization test for the thread-safety analysis front end. Risk is parentheses stripping happening too late or not at all, leading to inconsistent attribute enforcement.
