# Research: sources/llvm-project/clang/test/SemaCXX/restrict-this.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/restrict-this.cpp`
Positive test for `__restrict` on member functions and propagation to `this` inside nested lambdas, while ensuring by-value `*this` capture drops restrictness. Important symbols are `C::f`, `TC<T>::f`, and namespaces `gh18121`, `gh42411`, `gh82941`. Integration role is type formation for implicit object parameters and lambda captures; study note is that the static asserts document the exact `decltype(this)` and `decltype((v))` expectations.
