# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-class.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-class.cpp`
Purpose: tests C++11 class-member initialization rules, especially in-class initializers for static members and default member initializers. Important symbols: invalid static members `si`, `ci`, `nci`, `cvi`; float cases in `rdar8367341::A`; and template/default-member interactions in `DefaultMemberInitSelf` and `composed_templates::Zero`. Dependencies are constant-expression evaluation, class completeness, and instantiation of default member initializers while parsing others. Integration role: covers multiple sema subsystems that all hang off class definition processing. Risk/study note: several cases are regression-oriented “don’t mis-handle parser state / this override / out-of-line requirements” rather than pure standard-law tests.
