# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx0x-no-extra-copy.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx0x-no-extra-copy.cpp`
Purpose: the C++11 counterpart proving the extra C++03 copy check no longer applies. The same `X1`-`X5` patterns are accepted for binding, and overload set `g<X3>` becomes ambiguous because SFINAE no longer discards one path. Integration role: regression coverage for the language model shift from copy-permitted to direct binding.
