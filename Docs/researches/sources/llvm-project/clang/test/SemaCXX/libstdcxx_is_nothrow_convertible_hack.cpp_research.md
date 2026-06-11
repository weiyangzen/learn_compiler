# Research: sources/llvm-project/clang/test/SemaCXX/libstdcxx_is_nothrow_convertible_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libstdcxx_is_nothrow_convertible_hack.cpp`
- `Purpose / integration`: Same pattern as the libc++ reserved-identifier tests, but for `__is_nothrow_convertible`. It checks that a keyword-like builtin name can be reclaimed as an identifier with warning.
- `Key points`: `struct __is_nothrow_convertible { using type = T; };` must parse and remain usable in `Same`. Risk is tokenizer / parser changes that stop honoring the compatibility escape hatch.
