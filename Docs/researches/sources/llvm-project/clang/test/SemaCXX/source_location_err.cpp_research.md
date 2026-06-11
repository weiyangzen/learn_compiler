# Research: sources/llvm-project/clang/test/SemaCXX/source_location_err.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/source_location_err.cpp`
Negative companion to the prior file that validates structural requirements for `std::source_location::__impl` and template-argument restrictions on `__builtin_source_location()`. The `TEST` macro selects variants for missing `__impl`, wrong layout, inheritance, and a valid odd layout with deduplication / NTTP checks. Integration role is builtin contract enforcement and recovery diagnostics; study note is that case 5 also checks deduplication semantics by comparing pointer identity after `#line` remapping.
