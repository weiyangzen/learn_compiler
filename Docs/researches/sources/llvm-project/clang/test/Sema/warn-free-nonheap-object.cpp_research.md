# Research: sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.cpp`
- Purpose: C++ counterpart for `-Wfree-nonheap-object`, extending coverage to namespace-qualified `std::free`, references, conversion operators, member functions, and temporaries.
- Important symbols/config: custom `std::malloc/std::free`; helper overloads `free_reference` and `std_free_reference`; `struct S` with conversion to `char *`, heap-backed members, and `CFree`/`CXXFree` methods.
- Dependencies/integration: exercises C++11 parsing, overload resolution, implicit conversions, `static_cast<char&&>`, and exact diagnostic spelling differences between `free` and `std::free`.
- Risks/study notes: retains the same control-flow limitation as the C test; it also checks that dereferencing heap-allocated chars passed by reference to `free` is not falsely diagnosed.
