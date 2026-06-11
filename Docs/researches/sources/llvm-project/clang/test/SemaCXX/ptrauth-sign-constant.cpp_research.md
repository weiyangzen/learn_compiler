# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-sign-constant.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-sign-constant.cpp`
Small negative test for `__builtin_ptrauth_sign_constant` in constant expressions. The only substantive symbol is `compare_result`, which asserts that comparing the signed opaque address against `&n` is not a constant expression. Integration role is constexpr diagnostics for ptrauth intrinsics; study note is that the test is intentionally minimal and targeted at opaque-address semantics.
