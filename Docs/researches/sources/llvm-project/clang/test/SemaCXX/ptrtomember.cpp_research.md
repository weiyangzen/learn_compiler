# Research: sources/llvm-project/clang/test/SemaCXX/ptrtomember.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrtomember.cpp`
Negative test for misuse of member pointers: calling data members as functions, taking addresses of bit-fields, and referring to member functions without invoking them. Important symbols are `foo`, `pf/anon_pf`, and `f3`, which trigger distinct diagnostics for bit-fields, non-static member functions, and invalid casts from member function expressions. Integration role is basic member-pointer semantic checking; study note is that many failures are phrased as “must be called,” so this file helps distinguish expression formation from invocation.
