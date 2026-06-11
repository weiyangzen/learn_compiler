# Research: sources/llvm-project/clang/test/Analysis/returns_nonnull-attribute.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/returns_nonnull-attribute.cpp`
Purpose: checks that `__attribute__((returns_nonnull))` feeds core nullability reasoning. A pointer from `foo()` should be assumed non-null, unlike one from an otherwise identical unannotated function.

Important symbols/configuration: `test_foo` dereferences `x` after a pointless null check and expects no warning; `test_foo_no_attribute` expects a null-deref warning. `test(void *(*f)(void))` is a compiler-robustness case for generic function-pointer calls.

Dependencies/integration role: depends on `core` and `apiModeling.TrustReturnsNonnull`. It is a narrow attribute-modeling regression.

Risks/study notes: the attribute is trusted strongly enough to suppress a dereference warning, so incorrect annotations can hide defects. The contrast between the two test functions is the whole contract.
