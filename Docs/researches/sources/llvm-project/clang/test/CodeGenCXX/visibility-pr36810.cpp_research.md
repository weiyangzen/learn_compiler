# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-pr36810.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-pr36810.cpp`
This regression checks that a default-visible class template specialization using `std::shared_ptr` with `__type_visibility__("default")` still emits its member definition with the expected visibility even when an unrelated global `g` may or may not be defined. The key symbol is `i<>::foo()`. Risk is hidden/default visibility interaction through template default arguments and type-visible library templates.
