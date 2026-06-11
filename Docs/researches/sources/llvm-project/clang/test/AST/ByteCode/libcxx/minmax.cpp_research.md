# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/minmax.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/minmax.cpp`
Large no-diagnostics libc++ ranges/string regression focused on `std::ranges::minmax` over a subrange of moved `std::string`s. Visible dependencies include concept scaffolding, `move_iterator`, dynamically allocated `basic_string`, `char_traits::compare/copy`, and `minmax_result`; the bug class is dead dynamic blocks during destruction, so this file primarily guards lifetime and deallocation ordering.
