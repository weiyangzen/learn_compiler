# Research: sources/llvm-project/clang/test/SemaCXX/overload-0x.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-0x.cpp`
Mixed C++03/C++11 overload-resolution regression file, emphasizing how string-literal-to-`char*` ill-formedness changes best-candidate selection and SFINAE behavior. Important namespaces are `PR16314`, `warn_if_best`, `userdefined_vs_illformed`, and `sfinae_test`. Integration is overload ranking plus mode-dependent standard conversion legality.
