# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-cursory-default-delete.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-cursory-default-delete.cpp`
Purpose: broad coverage for implicit/defaulted/deleted special members, especially default initialization of `const` objects and when defaulted members become deleted or ill-formed. Important symbols include `non_copiable`, `non_const_copy`, many “const object” structs (`some_init*`, `param_pack_ctor*`), and redeclaration/error cases in `DefaultDelete`, `DeleteDefault`, `except_spec_*`, and deleted templates declared too late. Dependencies span overload resolution, implicit constructor synthesis, exception specifications, and first-declaration rules for `= delete`. Integration role: stress-tests the “cursory” viability checks Clang performs before fully instantiating special members. Risk/study note: several `FIXME`s mark known holes around exception-spec compatibility and late-deleted template diagnostics.
